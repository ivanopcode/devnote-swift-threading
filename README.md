# Swift Threading & Concurrency

Development notes and patterns for Swift concurrency primitives (iOS 18+)

## Table of Contents

- [Synchronization Framework](#synchronization-framework)
  - [Mutex](#mutex)
  - [Lock Recursion and Concurrency Primitives](#lock-recursion-and-concurrency-primitives)
  - [Atomic](#atomic)
  - [AtomicLazyReference](#atomiclazyreference)
- [Structured Concurrency](#structured-concurrency)
  - [async/await](#asyncawait)
  - [TaskGroup](#taskgroup)
  - [Actor](#actor)
- [Legacy Synchronization](#legacy-synchronization)
  - [NSLock](#nslock)
  - [NSRecursiveLock](#nsrecursivelock)
  - [DispatchQueue](#dispatchqueue)
  - [DispatchSemaphore](#dispatchsemaphore)
  - [OSAllocatedUnfairLock](#osallocatedunfairlock)
  - [pthread_mutex](#pthread_mutex)
- [Legacy Concurrency](#legacy-concurrency)
  - [DispatchQueue.async](#dispatchqueueasync)
  - [OperationQueue](#operationqueue)
  - [Thread](#thread)
- [Best Practices](#best-practices)

---

## Synchronization Framework

### Mutex

The `Mutex<Value>` type provides a synchronization primitive for protecting shared mutable state through mutual exclusion. Introduced in iOS 18.0 and macOS 15.0 as part of the Synchronization framework, it represents Apple's modern approach to thread-safe state management, offering a type-safe alternative to traditional locking mechanisms.

#### Fundamental Characteristics

A mutex operates as a non-recursive exclusive lock, ensuring that only one execution context accesses the protected value at any given time. The generic `Value` parameter allows the mutex to protect any type conforming to `~Copyable`, providing compile-time type safety for the protected state.

The mutex exposes two primary operations:

- `withLock(_:)` acquires the lock, blocking the calling thread if necessary, executes the provided closure with exclusive access to the protected value, and releases the lock upon completion.
- `withLockIfAvailable(_:)` attempts non-blocking acquisition, returning `nil` if the lock is currently held by another thread.

Both operations return the closure's result, enabling patterns where protected state can be read and transformed atomically.

#### Concurrency Model and Thread Blocking

The mutex implementation relies on thread blocking for contention management. When a thread invokes `withLock(_:)` while another thread holds the lock, the calling thread enters a blocked state, relinquishing CPU resources until the lock becomes available. This blocking behavior, while efficient for traditional multi-threaded programming, introduces significant complications in Swift's structured concurrency model.

Swift's concurrency runtime employs a cooperative threading model with a bounded thread pool. The global concurrent executor typically maintains between 2 and N threads (where N commonly equals the number of processor cores minus one). This limited thread pool is shared across all async tasks in the application. When a thread blocks inside a mutex, that thread becomes unavailable to the executor, effectively reducing the system's capacity to make forward progress on other tasks.

Consider the resource manager implementation:

```swift
import Synchronization

struct Resource {
    let id: String
    let data: Data
}

class ResourceManager {
    private let cache = Mutex<[String: Resource]>([:])
    
    func save(_ resource: Resource, key: String) {
        cache.withLock { $0[key] = resource }
    }
    
    func get(_ key: String) -> Resource? {
        cache.withLock { $0[key] }
    }
    
    func remove(_ key: String) {
        cache.withLock { $0.removeValue(forKey: key) }
    }
    
    func getAll() -> [Resource] {
        cache.withLock { Array($0.values) }
    }
}
```

In this implementation, operations are strictly serialized. When Thread A calls `save(_:key:)` and Thread B simultaneously calls `get(_:)`, one thread acquires the lock and executes its operation to completion while the other blocks. The dictionary never experiences concurrent access, eliminating race conditions. However, this serialization applies equally to both reads and writes—unlike reader-writer locks, the mutex provides no optimization for read-heavy workloads.

#### Forward Progress Violations

The interaction between mutex blocking and Swift's concurrency model creates a fundamental tension with the forward progress guarantee. Swift's cooperative concurrency assumes that tasks periodically yield control, allowing the runtime to schedule other work. Blocking primitives violate this assumption by holding threads in a non-yielding state.

The severity of this violation scales with the duration of the critical section. Brief operations, such as dictionary insertions or simple arithmetic, typically complete in microseconds and pose minimal risk. Extended operations within a lock fundamentally compromise the concurrency model.

Consider an image processing pipeline:

```swift
class ImageCache {
    private let cache = Mutex<[URL: UIImage]>([:])
    
    func process(_ urls: [URL]) async {
        await withTaskGroup(of: Void.self) { group in
            for url in urls {
                group.addTask {
                    let image = await self.downloadImage(url)
                    // Critical section spans expensive CPU operation
                    self.cache.withLock { 
                        $0[url] = image.resized(to: targetSize) // 50-100ms
                    }
                }
            }
        }
    }
}
```

Each image resize operation blocks an executor thread for 50-100 milliseconds. Processing 100 images serially within the lock consumes over five seconds of executor thread time. With a four-thread executor pool, this represents 1.25 seconds where 25% of the system's concurrency capacity is unavailable. Other async tasks—including UI updates, network operations, and user interactions—experience degraded responsiveness or complete starvation.

The main actor presents an extreme case. Operating on a single thread (the main queue), any blocking operation on the main actor directly translates to UI unresponsiveness:

```swift
@MainActor
class ViewController {
    private let data = Mutex<[Item]>([])
    
    func updateUI() {
        // Blocks the sole main thread
        data.withLock { items in
            self.tableView.reloadData()  // 100ms
        }
    }
}
```

During the 100-millisecond critical section, the entire UI becomes unresponsive. Touch events queue, animations stutter, and the application appears frozen to the user.

#### Deadlock Scenarios

Beyond forward progress concerns, mutex usage introduces classical deadlock risks. Three primary patterns commonly lead to deadlock conditions:

**Lock Ordering Inversions.** When multiple mutexes protect related state, inconsistent lock acquisition ordering between threads creates circular wait conditions:

```swift
class BankAccount {
    private let balance = Mutex<Int>(1000)
    private let transactions = Mutex<[Transaction]>([])
    
    func transfer(amount: Int) {
        balance.withLock { b in
            // Thread A: holds balance, waits for transactions
            // Thread B: holds transactions, waits for balance
            // Result: deadlock
            transactions.withLock { t in
                b -= amount
                t.append(Transaction(amount))
            }
        }
    }
}
```

Thread A acquires `balance`, then blocks waiting for `transactions`. Simultaneously, Thread B acquires `transactions` and blocks waiting for `balance`. Neither thread can proceed, resulting in permanent deadlock.

**Non-Recursive Reentrancy.** The `Mutex` type explicitly prohibits recursive acquisition. A thread that already holds a lock and attempts to reacquire it will deadlock with itself:

```swift
class Counter {
    private let value = Mutex<Int>(0)
    
    func increment() {
        value.withLock { v in
            v += 1
            validateAndLog()  // Calls method that also acquires lock
        }
    }
    
    private func validateAndLog() {
        value.withLock { v in  // Deadlock: same thread attempts reacquisition
            print("Value: \(v)")
        }
    }
}
```

**Actor Isolation Conflicts.** Mixing synchronous locking with asynchronous actor isolation creates subtle deadlock opportunities:

```swift
actor Service {
    private let cache = Mutex<[String: Data]>([:])
    
    func update(_ key: String) async {
        cache.withLock { c in
            // Suspension point within lock creates deadlock risk
            let data = await self.fetchData()  // Requires actor isolation
            c[key] = data
        }
    }
}
```

The `await` expression attempts to suspend while holding the mutex. If `fetchData()` or any dependent operation requires reacquiring the actor's lock, circular waiting results.

#### Appropriate Usage Contexts

Given these constraints, mutex usage should be confined to specific contexts:

**Synchronous Code Paths.** Mutexes integrate naturally with traditional synchronous APIs where blocking is expected and acceptable. Legacy codebases, Objective-C bridges, and synchronous utilities represent appropriate domains.

**Minimal Critical Sections.** Operations completing in microseconds—simple property updates, flag checks, collection insertions—justify mutex protection. The key criterion is whether the operation's duration remains negligible relative to typical thread scheduling quantums (1-10ms).

**Actor-Incompatible Requirements.** Certain patterns resist actor modeling. Synchronous callbacks, ref-counted resource management, or integration with thread-unsafe C libraries may necessitate explicit locking. In such cases, mutex provides a safer alternative to `NSLock` or dispatch queue barriers.

#### Migration to Actor Isolation

For code operating within Swift's structured concurrency model, actor isolation typically provides a superior alternative. Actors ensure mutual exclusion through the runtime's cooperative scheduling rather than thread blocking:

```swift
actor ResourceStore {
    private var cache: [String: Resource] = [:]
    
    func save(_ resource: Resource, key: String) {
        cache[key] = resource
    }
    
    func get(_ key: String) -> Resource? {
        cache[key]
    }
    
    func remove(_ key: String) {
        cache.removeValue(forKey: key)
    }
    
    func getAll() -> [Resource] {
        Array(cache.values)
    }
}
```

The actor eliminates explicit locking syntax while maintaining serialization guarantees. Methods automatically become `async`, enabling suspension rather than blocking. The runtime ensures that only one task executes within the actor at any time, but suspended tasks yield their threads back to the executor pool.

Actor isolation does impose constraints. All access becomes asynchronous, requiring `await` at call sites. For applications already structured around async/await, this represents no additional burden. For synchronous code requiring immediate access, the architectural mismatch may justify mutex usage despite its limitations.

#### Summary

The `Mutex` type provides a modern, type-safe mechanism for protecting mutable state in multi-threaded contexts. Its design offers clear improvements over legacy primitives like `NSLock`, particularly in type safety and closure-based critical sections. However, its blocking semantics fundamentally conflict with Swift's concurrency model.

Developers must carefully evaluate whether mutex protection suits their execution context. Synchronous code paths with brief critical sections represent appropriate usage. Async functions, extended operations, or main actor contexts require alternative approaches—primarily actor isolation. Understanding these trade-offs enables informed decisions about concurrency primitive selection in Swift applications.

---

### Lock Recursion and Concurrency Primitives

Modern concurrent programming presents developers with a spectrum of synchronization primitives, each embodying distinct trade-offs between performance, semantics, and safety. Understanding the fundamental distinctions between recursive and non-recursive locks, fairness guarantees, and actor-based isolation models enables informed architectural decisions in Swift applications.

#### Recursive vs Non-Recursive Locks

The concept of lock recursion addresses a fundamental question: what occurs when a thread holding a lock attempts to acquire that same lock again? The answer to this question divides locks into two categories with profoundly different semantics.

##### Non-Recursive Locks

A **non-recursive lock** (also termed a **non-reentrant lock**) maintains no notion of ownership beyond binary availability. Once acquired, any subsequent acquisition attempt—even by the owning thread—results in blocking behavior. Since the thread already holds the lock and simultaneously waits for its release, the inevitable outcome is self-deadlock.

This behavior manifests clearly in Swift's `Mutex`:

```swift
class Counter {
    private let value = Mutex<Int>(0)
    
    func increment() {
        value.withLock { v in
            v += 1
            log()  // Invokes method that also acquires lock
        }
    }
    
    func log() {
        value.withLock { v in  // Deadlock: thread blocks waiting for itself
            print("Value: \(v)")
        }
    }
}
```

When `increment()` calls `log()` while holding the mutex, the thread attempts to reacquire the lock it already owns. The mutex, having no ownership tracking mechanism, treats this as a normal acquisition attempt by a competing thread. The owning thread blocks, waiting for a release that can never occur because only the blocked thread can execute the code that would release the lock.

Additional non-recursive implementations in the Apple ecosystem include `NSLock` and `OSAllocatedUnfairLock`:

```swift
// NSLock
let lock = NSLock()
lock.lock()
lock.lock()  // Deadlock: no ownership tracking
lock.unlock()

// OSAllocatedUnfairLock (iOS 16.0+)
let lock = OSAllocatedUnfairLock()
lock.lock()
lock.lock()  // Deadlock: unfair locks are non-recursive
lock.unlock()
```

##### Recursive Locks

A **recursive lock** (or **reentrant lock**) maintains per-thread ownership state and an acquisition counter. When a thread acquires the lock, the implementation records the thread identifier and sets the counter to one. Subsequent acquisition attempts by the same thread increment the counter rather than blocking. The lock becomes available to other threads only when the counter returns to zero through matching unlock operations.

`NSRecursiveLock` demonstrates this behavior:

```swift
class Counter {
    private let lock = NSRecursiveLock()
    private var value = 0
    
    func increment() {
        lock.lock()         // Acquires lock, counter = 1
        value += 1
        log()               // Succeeds: recursive acquisition
        lock.unlock()       // Counter = 0, releases to other threads
    }
    
    func log() {
        lock.lock()         // Same thread, counter = 2
        print("Value: \(value)")
        lock.unlock()       // Counter = 1, still held
    }
}
```

The POSIX threading library provides recursive mutex support through explicit configuration:

```swift
var attr = pthread_mutexattr_t()
pthread_mutexattr_init(&attr)
pthread_mutexattr_settype(&attr, PTHREAD_MUTEX_RECURSIVE)

var mutex = pthread_mutex_t()
pthread_mutex_init(&mutex, &attr)

pthread_mutex_lock(&mutex)      // Initial acquisition
pthread_mutex_lock(&mutex)      // Recursive acquisition (same thread)
pthread_mutex_unlock(&mutex)    // Decrements counter
pthread_mutex_unlock(&mutex)    // Releases to other threads
```

#### Lock Type Taxonomy

The broader landscape of locking primitives extends beyond simple recursion semantics:

| Lock Type | Recursive? | Swift Example | Primary Use Case |
|-----------|-----------|---------------|------------------|
| **Non-recursive mutex** | No | `Mutex<T>`, `NSLock` | General protection, performance-critical paths |
| **Recursive mutex** | Yes | `NSRecursiveLock`, `pthread_mutex_t` (RECURSIVE) | Complex call graphs, legacy integration |
| **Reader-writer lock** | Varies | `pthread_rwlock_t` | Read-dominant workloads |
| **Unfair lock** | No | `OSAllocatedUnfairLock` | Low-level, high-performance scenarios |
| **Spin lock** | No | `OSSpinLock` (deprecated, unsafe) | Historically for ultra-short sections |

##### Unfair Locks

The term "unfair" in the context of `OSAllocatedUnfairLock` refers to the absence of fairness guarantees in lock acquisition ordering. Traditional "fair" locks maintain a queue of waiting threads and grant the lock in FIFO order, ensuring that no thread experiences indefinite starvation. Unfair locks make no such guarantees—when the lock becomes available, any waiting thread may acquire it, including threads that arrived more recently than others.

This design choice yields measurable performance advantages. Fair lock implementations require maintaining ordered wait queues and performing queue operations on each acquisition and release. Unfair locks can employ simpler, faster synchronization primitives—often reducing to atomic compare-and-swap operations without queue management overhead.

The trade-off manifests in pathological scenarios where high contention allows recently arrived threads to repeatedly acquire the lock while older waiters starve. In practice, such scenarios occur rarely in well-designed systems. The performance benefit typically outweighs the theoretical starvation risk, leading to widespread adoption of unfair locks for performance-critical code.

`OSAllocatedUnfairLock`, introduced in iOS 16.0, represents Apple's modern unfair lock primitive:

```swift
import os

final class LowLevelCache {
    private let lock = OSAllocatedUnfairLock()
    private var storage: [String: Data] = [:]
    
    func get(_ key: String) -> Data? {
        lock.lock()
        defer { lock.unlock() }
        return storage[key]
    }
    
    func set(_ key: String, value: Data) {
        lock.lock()
        defer { lock.unlock() }
        storage[key] = value
    }
}
```

This primitive explicitly targets scenarios where maximum performance takes precedence over fairness guarantees. The lock offers no recursion support—reacquisition attempts by the owning thread result in deadlock, consistent with its optimization for minimal overhead.

#### Performance and Design Implications

The distinction between recursive and non-recursive locks extends beyond mere semantics into tangible performance and architectural consequences.

##### Performance Characteristics

Non-recursive locks demonstrate superior performance characteristics across multiple dimensions:

**Reduced Overhead.** Without ownership tracking, the implementation need not maintain thread identifiers or acquisition counters. Lock and unlock operations reduce to atomic state transitions—typically single atomic compare-and-swap instructions on modern architectures.

**Memory Efficiency.** The lock structure requires only sufficient state to represent availability (often a single byte or word). Recursive locks must store thread identifiers (pointer-sized on 64-bit systems) and counters, increasing memory footprint.

**Cache Behavior.** Smaller data structures exhibit better cache locality, particularly relevant for locks embedded in frequently accessed objects. The performance difference scales with the number of lock instances in an application.

Microbenchmarks consistently demonstrate that non-recursive locks outperform recursive variants by 10-30% for simple acquisition/release cycles. The gap widens in highly concurrent scenarios where cache coherence traffic dominates performance.

##### Architectural Implications

Beyond performance, recursion semantics shape program architecture in subtle but significant ways.

**Explicit Call Graph Structure.** Non-recursive locks force developers to confront lock acquisition boundaries explicitly. The impossibility of recursive acquisition demands clear separation between public interfaces that acquire locks and internal methods that assume lock ownership. This constraint naturally leads to better-factored code:

```swift
// Non-recursive design enforces separation
class DataStore {
    private let lock = Mutex<Database>(...)
    
    // Public API: acquires lock
    func save(_ item: Item) {
        lock.withLock { db in
            self.performSave(item, in: &db)
        }
        notifyObservers()  // Outside lock: clear temporal separation
    }
    
    // Private implementation: assumes lock held
    private func performSave(_ item: Item, in database: inout Database) {
        database.insert(item)
        // Cannot accidentally reacquire lock
    }
}
```

**Hidden Coupling Prevention.** Recursive locks permit call chains that hide reentrancy dependencies. A method may acquire a lock, call another method that independently acquires the same lock, with neither being obviously wrong in isolation:

```swift
// Recursive lock hides architectural problem
class DataStore {
    private let lock = NSRecursiveLock()
    
    func save(_ item: Item) {
        lock.lock()
        database.insert(item)
        notifyObservers()  // Observers may call back into save()
        lock.unlock()
    }
    
    func observerCallback() {
        lock.lock()  // Succeeds due to recursion
        // Creates hidden circular dependency
        lock.unlock()
    }
}
```

This pattern compiles and executes without error but establishes fragile coupling between components. Refactoring either method requires understanding the implicit reentrancy contract. Non-recursive locks surface this issue immediately through deadlock, forcing architectural correction.

**Lock Ordering Discipline.** In systems with multiple locks, preventing deadlock requires consistent lock acquisition ordering. Recursive locks complicate reasoning about ordering because the set of held locks varies across the call stack. Non-recursive semantics make held locks explicit at each scope boundary.

#### Swift Actors and Reentrancy

Swift's actor model presents a fundamentally different approach to synchronization, one that eschews explicit locks in favor of isolation boundaries enforced by the language runtime. Understanding how actors handle reentrancy requires examining their execution model.

##### Actor Isolation Semantics

An actor defines an isolation domain wherein mutable state can be accessed. The Swift runtime ensures that at most one task executes within an actor's isolation domain at any instant. This guarantee manifests through implicit serialization: calls to actor methods from outside the actor's isolation domain automatically become asynchronous and queue behind any currently executing work.

Consider a basic actor implementation:

```swift
actor Counter {
    private var value = 0
    
    func increment() {
        value += 1
        log()
    }
    
    func log() {
        print("Value: \(value)")
    }
}

// Usage
let counter = Counter()
await counter.increment()  // Awaits entry to actor's isolation domain
```

When `increment()` calls `log()`, no lock acquisition occurs. Both methods execute within the same isolation domain, having already gained access through the initial `await counter.increment()` call. The runtime makes no distinction between the initial entry and internal method calls—there is no "lock" to recursively acquire.

##### Actor Reentrancy Model

Actors in Swift employ a **reentrant** execution model, though the semantics differ fundamentally from recursive locks. Reentrancy in the actor context means that suspension points (`await` expressions) allow other tasks to interleave execution within the actor's isolation domain.

```swift
actor DataStore {
    private var cache: [String: Data] = [:]
    
    func update(_ key: String) async {
        let data = await fetchFromNetwork(key)  // Suspension point
        cache[key] = data  // Cache may have been modified by other tasks
    }
    
    func get(_ key: String) -> Data? {
        cache[key]
    }
}
```

When `update(_:)` suspends at the `await` expression, the actor's isolation domain becomes available. Other tasks waiting to enter the actor—such as concurrent `get(_:)` calls—may execute during this suspension. Upon resumption, `update(_:)` must account for the possibility that `cache` has been modified by interleaved tasks.

This behavior contrasts sharply with recursive locks, where lock holders maintain exclusivity across all operations, synchronous or asynchronous. Actors sacrifice this stronger isolation for the ability to perform asynchronous work without blocking threads—a necessary trade-off for the cooperative concurrency model.

**Why Actors Must Be Reentrant.** Consider what would occur if actors maintained exclusive isolation across suspension points, behaving like non-reentrant locks:

```swift
actor DataStore {
    private var cache: [String: Data] = [:]
    
    func update(_ key: String) async {
        // Hypothetical: actor maintains exclusive lock during await
        let data = await fetchFromNetwork(key)  // Thread blocks here
        cache[key] = data
    }
}

// Concurrent usage
let store = DataStore()
await withTaskGroup(of: Void.self) { group in
    group.addTask { await store.update("key1") }
    group.addTask { await store.update("key2") }
    group.addTask { await store.get("key3") }
}
```

If the actor held exclusive isolation during the `await fetchFromNetwork(key)` call, the executing thread would block—waiting for network I/O while preventing any other task from accessing the actor. The second `update()` call and the `get()` call would queue indefinitely, despite performing unrelated work. With a limited executor thread pool, this creates the same forward progress violations that plague `Mutex` usage in async contexts.

Worse, consider a scenario where `fetchFromNetwork()` internally needs to access another actor or perform async work that depends on the same executor pool. The blocked thread cannot service these dependencies, potentially creating deadlock conditions where tasks wait for resources that can never become available because the threads needed to produce them are blocked.

Actor reentrancy resolves this by releasing isolation during suspension. When `update(_:)` reaches `await`, the actor becomes available for other work. The `get()` call can execute immediately, and the second `update()` can begin its network fetch concurrently. The suspended task resumes when its async operation completes, reacquiring actor isolation to perform the final cache update.

This design enables efficient resource utilization—threads service other work during I/O waits rather than blocking—but introduces a programming model where state may change between suspension and resumption. Developers must design actor methods defensively, validating assumptions after each `await`:

```swift
actor DataStore {
    private var cache: [String: Data] = [:]
    
    func updateIfNeeded(_ key: String) async {
        guard cache[key] == nil else { return }  // Check 1: cache empty
        
        let data = await fetchFromNetwork(key)   // Suspension: other tasks may run
        
        // Check 2: validate assumption still holds after suspension
        guard cache[key] == nil else { return }  // Prevent redundant work
        
        cache[key] = data
    }
}
```

The reentrancy trade-off represents a fundamental choice: actors prioritize system-wide progress and thread efficiency over per-task isolation guarantees. This aligns with Swift's concurrency philosophy—cooperative scheduling maximizes throughput by ensuring threads remain productive, accepting that individual tasks must handle interleaving explicitly.

##### Actor vs Mutex: Architectural Trade-offs

The actor model and explicit locking represent fundamentally different concurrency philosophies:

**Synchronization Mechanism.**
- Actors: Compiler-enforced isolation with runtime serialization
- Mutex: Developer-managed locks with manual critical sections

**Blocking Behavior.**
- Actors: Non-blocking suspension; threads remain available to executor
- Mutex: Thread blocking; reduces executor capacity during contention

**Reentrancy.**
- Actors: Reentrant across suspension points; allows interleaving
- Mutex (non-recursive): Non-reentrant; same-thread reacquisition deadlocks
- NSRecursiveLock: Reentrant; same-thread reacquisition succeeds

**API Surface.**
- Actors: All cross-isolation calls become `async`
- Mutex: Synchronous API preserved; blocking is invisible to callers

**Use Case Fit.**
- Actors: Natural fit for async/await workflows, network operations, UI updates
- Mutex: Essential for synchronous APIs, legacy integration, non-suspendable contexts

The actor implementation does not employ recursive locks internally. Instead, the runtime maintains per-actor execution queues and tracks which task currently holds isolation. This design enables non-blocking suspension while maintaining mutual exclusion—a capability impossible with traditional locking primitives.

#### Practical Selection Criteria

Choosing among these primitives requires evaluating multiple factors specific to each synchronization point:

**For new Swift code in async/await contexts:** Prefer actors. The language-level integration, compiler verification, and non-blocking semantics align with Swift's concurrency model. Actors prevent common errors (data races, forgotten locks) through static checking rather than runtime defense.

**For synchronous APIs requiring minimal overhead:** Use `Mutex<T>` for simple state protection or `OSAllocatedUnfairLock` when maximum performance is essential and the protected operations complete in microseconds. Accept the non-recursive constraint as a design benefit that enforces clear separation of concerns.

**For legacy Objective-C bridge code with unpredictable call chains:** Consider `NSRecursiveLock` when refactoring to eliminate reentrancy is impractical. Document the reentrancy contract explicitly and treat it as technical debt to be addressed in future iterations.

**For read-dominant workloads with expensive write operations:** Investigate reader-writer locks (`pthread_rwlock_t`) that allow concurrent reads while serializing writes. Note that Swift's Synchronization framework does not currently provide a native reader-writer primitive, requiring either unsafe C interop or actor-based alternatives.

**For main-thread-only state:** Leverage main actor isolation (`@MainActor`) rather than explicit locks. The single-threaded nature of the main actor eliminates synchronization overhead while providing clear isolation guarantees for UI state.

#### Common Pitfalls and Mitigations

Several recurring patterns lead to synchronization failures across all primitive types:

**Lock Ordering Violations.** Acquiring multiple locks in inconsistent orders creates circular wait conditions. Establish a global lock ordering (e.g., by memory address or logical hierarchy) and enforce it through code review and runtime assertions in debug builds.

**Excessive Critical Section Scope.** Long-running operations within locks degrade concurrency and, in the case of `Mutex`, violate forward progress guarantees. Profile lock hold times and refactor to minimize locked scope—compute expensive results outside locks and perform only the final state update under protection.

**Synchronous Operations in Actor Methods.** Calling blocking APIs or acquiring traditional locks within actor methods reintroduces thread blocking, undermining the actor model's benefits. Structure actor methods to rely exclusively on async operations, or explicitly document and justify any blocking behavior.

**Hidden Reentrancy Assumptions.** Whether using recursive locks or actors, reentrancy creates opportunities for state inconsistency. Document reentrancy guarantees explicitly and prefer designs that eliminate it: separate locking layers from business logic, use immutable data structures, or employ transactional update patterns.

#### Summary

The taxonomy of synchronization primitives reflects fundamental trade-offs in concurrent system design. Non-recursive locks optimize for performance and architectural clarity at the cost of reentrancy flexibility. Recursive locks accommodate complex call graphs but hide coupling and add overhead. Unfair locks maximize throughput by sacrificing starvation prevention. Actors eliminate explicit locking in favor of isolation domains but mandate asynchronous interfaces.

Swift's `Mutex` aligns with modern best practices: non-recursive semantics encourage clean separation of concerns, type-safe value protection prevents common errors, and explicit blocking behavior makes performance implications visible. For code operating within Swift's structured concurrency model, actors represent the recommended default—offloading synchronization complexity to the runtime while preserving the performance and safety benefits of cooperative scheduling.

The enduring lesson across all these primitives is that concurrency abstractions exist not to hide complexity but to make it explicit and manageable. Choosing the appropriate primitive requires understanding not only its surface-level API but its semantic guarantees, performance characteristics, and interaction with the broader execution model of the Swift runtime.

---

## Structured Concurrency

_Coming soon..._

## Legacy Synchronization

_Coming soon..._

## Legacy Concurrency

_Coming soon..._

## Best Practices

_Coming soon..._
