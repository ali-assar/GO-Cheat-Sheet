# Go Concurrency & Patterns Cheat Sheet

> A comprehensive reference guide for Go concurrency primitives, patterns, and best practices. Perfect for quick lookup and learning.

## Table of Contents

1. [Concurrency Primitives](#concurrency-primitives)
2. [Context Pattern](#context-pattern)
3. [Channel Patterns](#channel-patterns)
4. [Error Handling](#error-handling)
5. [Testing Patterns](#testing-patterns)
6. [Design Patterns](#design-patterns)
7. [Common Patterns](#common-patterns)
8. [Performance Tips](#performance-tips)
9. [Debugging](#debugging)
10. [Decision Trees](#decision-trees)

---

## Concurrency Primitives

### sync.WaitGroup

**Purpose:** Wait for multiple goroutines to complete.

**How it works:**
- `Add(n)` increments the counter by n
- `Done()` decrements the counter by 1
- `Wait()` blocks until counter reaches 0

```go
var wg sync.WaitGroup

// Start multiple goroutines
for i := 0; i < 3; i++ {
    wg.Add(1)  // Must call BEFORE starting goroutine
    go func(id int) {
        defer wg.Done()  // Always use defer
        // work
    }(i)
}

// Wait for all to complete
wg.Wait()
```

**Key Points:**
- ✅ Always call `Add()` **before** starting the goroutine
- ✅ Always use `defer wg.Done()` to ensure it's called even on panic
- ❌ Never call `Add()` inside the goroutine (race condition)

**Common Pattern:**
```go
// Wait with timeout
done := make(chan struct{})
go func() {
    wg.Wait()
    close(done)
}()

select {
case <-done:
    // All goroutines finished
case <-time.After(5 * time.Second):
    // Timeout
}
```

---

### sync.Mutex

**Purpose:** Mutual exclusion lock for protecting shared state.

```go
var mu sync.Mutex
var counter int

func increment() {
    mu.Lock()
    defer mu.Unlock()  // Always defer!
    counter++
}
```

**Key Points:**
- ✅ Always use `defer` to unlock (even on panic)
- ✅ Hold lock for minimal time
- ❌ Never call user code while holding lock (can cause deadlock)

---

### sync.RWMutex

**Purpose:** Read-write mutex for read-heavy scenarios.

**How it works:**
- Multiple readers can hold `RLock()` simultaneously
- Only one writer can hold `Lock()` (exclusive)
- Writer blocks all readers

```go
var mu sync.RWMutex
var data map[string]string

// Read operation (multiple can proceed)
func read(key string) string {
    mu.RLock()
    defer mu.RUnlock()
    return data[key]
}

// Write operation (exclusive)
func write(key, value string) {
    mu.Lock()
    defer mu.Unlock()
    data[key] = value
}
```

**When to use:**
- ✅ Many readers, few writers
- ✅ Read operations are frequent
- ❌ Don't use if writes are frequent (regular Mutex is better)

---

### sync.Once

**Purpose:** Ensure a function executes exactly once, even with concurrent calls.

```go
var once sync.Once
var config *Config

func getConfig() *Config {
    once.Do(func() {
        config = loadConfig()  // Only called once
    })
    return config
}
```

**Use Cases:**
- Lazy initialization
- Singleton pattern
- One-time setup

**Key Point:** `sync.Once` is thread-safe and more efficient than mutex for one-time initialization.

---

### atomic Operations

**Purpose:** Lock-free operations on simple values (faster than mutex for reads).

**Available Types:**
- `atomic.Bool` (Go 1.19+)
- `atomic.Int32`, `atomic.Int64`
- `atomic.Uint32`, `atomic.Uint64`
- `atomic.Uintptr`
- `atomic.Pointer[T]` (Go 1.19+)
- `atomic.Value` (for any type)

```go
// Boolean flag
var flag atomic.Bool
flag.Store(true)        // Write
value := flag.Load()    // Read

// Counter
var counter atomic.Uint64
counter.Add(1)          // Increment
value := counter.Load() // Read
counter.Store(100)      // Set value

// Any value (interface{})
var val atomic.Value
val.Store("hello")      // Write
str := val.Load().(string)  // Read (type assert)

// Pointer (Go 1.19+)
var ptr atomic.Pointer[string]
s := "hello"
ptr.Store(&s)
p := ptr.Load()
```

**When to use:**
- ✅ Simple values (bool, int, pointer)
- ✅ Read-heavy operations (lock-free reads)
- ✅ Single word values
- ❌ Complex structs (use mutex)
- ❌ Multiple related values (use mutex for consistency)

**Performance:** Atomic operations are ~10x faster than mutex for reads.

---

## Context Pattern

**Purpose:** Cancellation, deadlines, and request-scoped values.

### Creating Contexts

```go
// Background context (root)
ctx := context.Background()

// With cancellation
ctx, cancel := context.WithCancel(parentCtx)
defer cancel()  // Always cancel to prevent leaks

// With timeout
ctx, cancel := context.WithTimeout(parentCtx, 5*time.Second)
defer cancel()

// With deadline
deadline := time.Now().Add(5 * time.Second)
ctx, cancel := context.WithDeadline(parentCtx, deadline)
defer cancel()

// With value (for request-scoped data)
ctx := context.WithValue(parentCtx, "userID", "123")
```

### Using Context

```go
// Check cancellation
select {
case <-ctx.Done():
    return ctx.Err()  // context.Canceled or context.DeadlineExceeded
default:
    // continue
}

// In loops
for {
    select {
    case <-ctx.Done():
        return ctx.Err()
    case <-ticker.C:
        // do work
    }
}

// Pass to functions
func doWork(ctx context.Context) error {
    // Check cancellation periodically
    if ctx.Err() != nil {
        return ctx.Err()
    }
    // work
    return nil
}
```

### Best Practices

- ✅ Always check `ctx.Done()` in loops
- ✅ Pass context as first parameter
- ✅ Use `context.Background()` only at top level
- ✅ Always call `cancel()` to prevent leaks
- ❌ Don't store context in structs (pass explicitly)
- ❌ Don't use `context.WithValue` for optional parameters

---

## Channel Patterns

### Basic Operations

```go
// Unbuffered (synchronous)
ch := make(chan int)
ch <- 42        // Blocks until receiver ready
value := <-ch   // Blocks until sender ready

// Buffered (asynchronous)
ch := make(chan int, 10)  // Can hold 10 values
ch <- 42        // Non-blocking if buffer not full
value := <-ch   // Non-blocking if buffer not empty

// Closing
close(ch)       // Closes channel (broadcasts to all receivers)

// Receiving with check
value, ok := <-ch
if !ok {
    // Channel closed
}
```

### Select Statement

**Purpose:** Wait on multiple channel operations.

```go
select {
case <-ctx.Done():
    return ctx.Err()
case value := <-ch1:
    // Handle value from ch1
case ch2 <- data:
    // Sent to ch2
case <-time.After(1 * time.Second):
    // Timeout
default:
    // Non-blocking (if no case ready)
}
```

**Key Points:**
- `select` picks the **first ready** case (random if multiple ready)
- `default` makes it non-blocking
- All cases are evaluated, but only one executes

### Common Patterns

#### Timeout Pattern
```go
select {
case result := <-ch:
    // Got result
    return result
case <-time.After(5 * time.Second):
    // Timeout
    return errors.New("timeout")
}
```

#### Non-blocking Send
```go
select {
case ch <- value:
    // Sent successfully
default:
    // Channel full, skip or handle
}
```

#### Multiple Channels
```go
select {
case <-ch1:
    // ch1 ready
case <-ch2:
    // ch2 ready
case <-ch3:
    // ch3 ready
}
```

#### Fan-in Pattern
```go
func fanIn(ch1, ch2 <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for {
            select {
            case v := <-ch1:
                out <- v
            case v := <-ch2:
                out <- v
            }
        }
    }()
    return out
}
```

#### Fan-out Pattern
```go
func fanOut(in <-chan int, workers int) []<-chan int {
    outs := make([]<-chan int, workers)
    for i := 0; i < workers; i++ {
        out := make(chan int)
        go func() {
            defer close(out)
            for v := range in {
                out <- process(v)
            }
        }()
        outs[i] = out
    }
    return outs
}
```

---

## Error Handling

### Error Wrapping (Go 1.13+)

**Purpose:** Add context while preserving original error.

```go
import (
    "errors"
    "fmt"
)

// Wrap error
if err != nil {
    return fmt.Errorf("failed to connect: %w", err)  // %w preserves error
}

// Check wrapped errors
if errors.Is(err, sql.ErrNoRows) {
    // Handle specific error
}

// Type assertion on wrapped errors
var targetErr *MyError
if errors.As(err, &targetErr) {
    // Handle MyError
    fmt.Println(targetErr.Code)
}
```

### Custom Error Types

```go
type MyError struct {
    Code    string
    Message string
    Err     error
}

func (e *MyError) Error() string {
    if e.Err != nil {
        return fmt.Sprintf("[%s] %s: %v", e.Code, e.Message, e.Err)
    }
    return fmt.Sprintf("[%s] %s", e.Code, e.Message)
}

func (e *MyError) Unwrap() error {
    return e.Err  // Enables errors.Is() and errors.As()
}

// Usage
func doSomething() error {
    if err := operation(); err != nil {
        return &MyError{
            Code:    "OPERATION_FAILED",
            Message: "failed to perform operation",
            Err:     err,
        }
    }
    return nil
}
```

### Error Classification

```go
// Permanent vs Transient
func isPermanentError(err error) bool {
    if err == nil {
        return false
    }
    
    // Check error type
    var permErr *PermanentError
    if errors.As(err, &permErr) {
        return true
    }
    
    // Check error message (less ideal)
    errMsg := strings.ToLower(err.Error())
    permanentPatterns := []string{
        "revision mismatch",
        "key not found",
        "permission denied",
    }
    for _, pattern := range permanentPatterns {
        if strings.Contains(errMsg, pattern) {
            return true
        }
    }
    return false
}
```

---

## Testing Patterns

### Mock with Interface

**Pattern:** Use interfaces to enable mocking.

```go
// Define interface
type Database interface {
    GetUser(id string) (*User, error)
}

// Real implementation
type PostgresDB struct { /* ... */ }
func (db *PostgresDB) GetUser(id string) (*User, error) { /* ... */ }

// Mock implementation
type MockDB struct {
    users map[string]*User
    mu    sync.RWMutex
}

func (m *MockDB) GetUser(id string) (*User, error) {
    m.mu.RLock()
    defer m.mu.RUnlock()
    user, ok := m.users[id]
    if !ok {
        return nil, errors.New("not found")
    }
    return user, nil
}

// Test
func TestService(t *testing.T) {
    mockDB := &MockDB{users: make(map[string]*User)}
    service := NewService(mockDB)
    // test...
}
```

### Controllable Mocks

```go
type MockDB struct {
    GetUserFunc func(id string) (*User, error)  // Custom function
    failGet     bool                             // Failure flag
}

func (m *MockDB) GetUser(id string) (*User, error) {
    if m.GetUserFunc != nil {
        return m.GetUserFunc(id)  // Use custom function
    }
    if m.failGet {
        return nil, errors.New("get failed")
    }
    // Default behavior
    return &User{ID: id}, nil
}
```

### Wait for Condition

```go
func waitFor(t *testing.T, condition func() bool, timeout time.Duration, desc string) {
    deadline := time.Now().Add(timeout)
    ticker := time.NewTicker(10 * time.Millisecond)
    defer ticker.Stop()
    
    for {
        if condition() {
            return
        }
        if time.Now().After(deadline) {
            t.Fatalf("Timeout waiting for: %s", desc)
        }
        <-ticker.C
    }
}

// Usage
waitFor(t, func() bool {
    return service.IsReady()
}, 1*time.Second, "service to be ready")
```

### Test Concurrency

```go
func TestConcurrent(t *testing.T) {
    var wg sync.WaitGroup
    errors := make(chan error, 10)
    
    for i := 0; i < 10; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            if err := doWork(id); err != nil {
                errors <- err
            }
        }(i)
    }
    
    go func() {
        wg.Wait()
        close(errors)
    }()
    
    for err := range errors {
        t.Error(err)
    }
}
```

### Race Detector

```bash
# Run tests with race detector
go test -race ./...

# Build with race detector
go build -race ./cmd/app
```

---

## Design Patterns

### Interface-Based Design

**Purpose:** Decouple implementation from abstraction.

```go
// Define interface (what you need)
type Storage interface {
    Get(key string) ([]byte, error)
    Put(key string, value []byte) error
}

// Implementations
type FileStorage struct { /* ... */ }
type S3Storage struct { /* ... */ }
type MockStorage struct { /* ... */ }

// Client code works with interface
func processData(s Storage) error {
    data, err := s.Get("key")
    // ...
}
```

**Benefits:**
- Testability (easy to mock)
- Flexibility (swap implementations)
- Dependency inversion

### Adapter Pattern

**Purpose:** Bridge incompatible interfaces.

```go
// External library type
type NATSKeyValue struct { /* ... */ }

// Your interface
type KeyValue interface {
    Get(key string) ([]byte, error)
}

// Adapter
type natsAdapter struct {
    kv *NATSKeyValue
}

func (a *natsAdapter) Get(key string) ([]byte, error) {
    entry, err := a.kv.Get(key)
    if err != nil {
        return nil, err
    }
    return entry.Value(), nil
}
```

### State Machine Pattern

```go
const (
    StateInit     = "INIT"
    StateRunning  = "RUNNING"
    StateStopped  = "STOPPED"
)

type StateMachine struct {
    state atomic.Value
    mu    sync.Mutex
}

func (sm *StateMachine) Transition(newState string) error {
    sm.mu.Lock()
    defer sm.mu.Unlock()
    
    current := sm.state.Load().(string)
    if !isValidTransition(current, newState) {
        return errors.New("invalid transition")
    }
    
    sm.state.Store(newState)
    return nil
}
```

---

## Common Patterns

### Retry with Exponential Backoff

```go
func retryWithBackoff(ctx context.Context, fn func() error, maxRetries int) error {
    baseBackoff := 50 * time.Millisecond
    maxBackoff := 5 * time.Second
    
    for retry := 0; retry <= maxRetries; retry++ {
        err := fn()
        if err == nil {
            return nil
        }
        
        if retry == maxRetries {
            return err
        }
        
        // Exponential backoff: 50ms, 100ms, 200ms, 400ms, ...
        backoff := baseBackoff * time.Duration(1<<uint(retry))
        if backoff > maxBackoff {
            backoff = maxBackoff
        }
        
        select {
        case <-ctx.Done():
            return ctx.Err()
        case <-time.After(backoff):
        }
    }
    return errors.New("max retries exceeded")
}
```

### Jitter (Prevent Thundering Herd)

```go
func withJitter(base time.Duration, jitterPercent float64) time.Duration {
    jitter := time.Duration(float64(base) * jitterPercent * (rand.Float64()*2 - 1))
    return base + jitter
}

// Or fixed range
func randomJitter(min, max time.Duration) time.Duration {
    range_ := max - min
    return min + time.Duration(rand.Float64()*float64(range_))
}
```

### Heartbeat Loop

```go
func heartbeatLoop(ctx context.Context, interval time.Duration, fn func() error) {
    ticker := time.NewTicker(interval)
    defer ticker.Stop()
    
    consecutiveFailures := 0
    maxFailures := 3
    
    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            if err := fn(); err != nil {
                consecutiveFailures++
                if consecutiveFailures >= maxFailures {
                    return
                }
                continue
            }
            consecutiveFailures = 0
        }
    }
}
```

### Watcher Loop

```go
func watchLoop(ctx context.Context, watcher Watcher, handler func(Entry)) {
    defer watcher.Stop()
    
    for {
        select {
        case <-ctx.Done():
            return
        case entry, ok := <-watcher.Updates():
            if !ok {
                return  // Channel closed
            }
            if entry != nil {
                handler(entry)
            }
        }
    }
}
```

### Worker Pool

```go
func workerPool(ctx context.Context, workers int, jobs <-chan Job, results chan<- Result) {
    var wg sync.WaitGroup
    
    for i := 0; i < workers; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for {
                select {
                case <-ctx.Done():
                    return
                case job, ok := <-jobs:
                    if !ok {
                        return
                    }
                    results <- process(job)
                }
            }
        }()
    }
    
    go func() {
        wg.Wait()
        close(results)
    }()
}
```

### Graceful Shutdown

```go
func gracefulShutdown(ctx context.Context, timeout time.Duration, cleanup func()) error {
    // Signal shutdown
    cancel()
    
    // Wait for cleanup with timeout
    done := make(chan struct{})
    go func() {
        cleanup()
        close(done)
    }()
    
    select {
    case <-done:
        return nil
    case <-time.After(timeout):
        return errors.New("shutdown timeout")
    }
}
```

---

## Performance Tips

1. **Use atomic for read-heavy operations**
   - `atomic.Bool` is ~10x faster than `bool + mutex` for reads
   - Use when reads >> writes

2. **Use RWMutex for read-heavy scenarios**
   - Allows multiple concurrent readers
   - Use when reads >> writes and you need mutex features

3. **Buffer channels appropriately**
   - Size based on expected burst
   - Too small: blocking
   - Too large: memory waste

4. **Minimize lock hold time**
   - Do expensive work outside critical section
   - Don't call user code while holding lock

5. **Avoid channel allocations in hot paths**
   - Reuse channels when possible
   - Use sync.Pool for temporary channels

6. **Use sync.Pool for temporary objects**
   ```go
   var bufferPool = sync.Pool{
       New: func() interface{} {
           return make([]byte, 0, 1024)
       },
   }
   
   buf := bufferPool.Get().([]byte)
   defer bufferPool.Put(buf)
   ```

---

## Debugging

### Race Detector

```bash
# Test
go test -race ./...

# Build
go build -race ./cmd/app

# Run
./app
```

### Goroutine Leak Detection

```go
func TestGoroutineLeak(t *testing.T) {
    before := runtime.NumGoroutine()
    
    // Your code
    doSomething()
    
    // Wait a bit
    time.Sleep(100 * time.Millisecond)
    
    after := runtime.NumGoroutine()
    if after > before {
        t.Errorf("Potential goroutine leak: before=%d, after=%d", before, after)
    }
}
```

### Deadlock Detection

**Common causes:**
- Mutex locked twice (same goroutine)
- Channel send with no receiver
- Waiting on channel that never closes
- Circular lock dependencies

**Detection:**
- Use `go test -race`
- Use `go test -timeout` to detect hangs
- Use `runtime.Stack()` to see all goroutines

### Debugging Tools

```bash
# Get goroutine dump
kill -SIGQUIT <pid>

# Use pprof
go tool pprof http://localhost:6060/debug/pprof/goroutine

# Trace execution
go test -trace=trace.out ./...
go tool trace trace.out
```

---

## Decision Trees

### Need to share state?

```
Simple value (bool, int, pointer)?
├─ Yes → Use atomic operations
└─ No → Complex struct?
    ├─ Yes → Use mutex
    └─ No → Need communication?
        └─ Yes → Use channel
```

### Need to wait for goroutines?

```
Use sync.WaitGroup
- Add() before starting goroutine
- Done() when goroutine finishes
- Wait() to block until all done
```

### Need one-time initialization?

```
Use sync.Once
- Thread-safe
- More efficient than mutex
- Perfect for lazy initialization
```

### Need cancellation?

```
Use context.Context
- WithCancel() for manual cancellation
- WithTimeout() for time-based cancellation
- WithDeadline() for absolute time
- Always check ctx.Done() in loops
```

### Need timeout?

```
Use select with time.After()
select {
case result := <-ch:
    // got result
case <-time.After(5 * time.Second):
    // timeout
}
```

### Need to test?

```
1. Use interfaces for dependencies
2. Create mock implementations
3. Use channels for coordination
4. Use waitFor() helper for async tests
5. Always run with -race flag
```

---

## Golden Rules

1. ✅ **Always `defer` mutex unlocks** - Even on panic
2. ✅ **Always check `ctx.Done()` in loops** - Prevent leaks
3. ✅ **Always check `ok` when receiving from channels** - Detect closed channels
4. ✅ **Always have exit conditions in goroutines** - Prevent leaks
5. ✅ **Always use `-race` flag in tests** - Catch race conditions
6. ✅ **Always call `cancel()` for contexts** - Prevent leaks
7. ✅ **Always call `Add()` before starting goroutine** - Prevent race conditions
8. ✅ **Always use `defer wg.Done()`** - Ensure cleanup on panic
9. ✅ **Never call user code while holding lock** - Prevent deadlocks
10. ✅ **Never store context in structs** - Pass explicitly

---

## Additional Resources

- [Go Memory Model](https://go.dev/ref/mem)
- [Effective Go - Concurrency](https://go.dev/doc/effective_go#concurrency)
- [Go Concurrency Patterns](https://go.dev/blog/pipelines)
- [Advanced Go Concurrency Patterns](https://go.dev/blog/advanced-go-concurrency-patterns)
- [Go Race Detector](https://go.dev/doc/articles/race_detector)

---

**License:** This cheat sheet is provided as-is for educational purposes. Feel free to use and share!

**Contributing:** Found an error or want to add something? Open an issue or PR!
