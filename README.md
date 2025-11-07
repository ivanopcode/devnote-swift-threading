# Swift Threading & Concurrency

Development notes and patterns for Swift concurrency primitives

## Table of Contents

- [Synchronization Framework](#synchronization-framework)
  - [Mutex](#mutex)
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

## Structured Concurrency

_Coming soon..._

## Legacy Synchronization

_Coming soon..._

## Legacy Concurrency

_Coming soon..._

## Best Practices

_Coming soon..._
