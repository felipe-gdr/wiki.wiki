![Book cover image](https://images-na.ssl-images-amazon.com/images/I/51ezEd0Lw6L._SX377_BO1,204,203,200_.jpg)

http://jcip.net/


## Chapter 7: Cancellation and shutdown
> Java does not provide any mechanism for safely forcing a thread to stop what it is doing
`Thread.stop` and `Thread.suspend` were early attempts to allow this mechanisms, but were proven to be flawed and deprecated.

[Why Are Thread.stop, Thread.suspend, 
Thread.resume and Runtime.runFinalizersOnExit Deprecated?](https://docs.oracle.com/javase/1.5.0/docs/guide/misc/threadPrimitiveDeprecation.html)


> There is no safe way to preemptively stop a thread in Java, and therefore no safe way to preemptively stop a task. There are only cooperative mechanisms, by which the task and the code requesting cancellation follow an agreed-upon protocol.

For example: using a flag that the task checks periodically to verify if the caller has cancelled it
```
   while(!isCancelled) { // note: isCancelled should be volatile
      // do things
   }
```

### interrupt()

Calling `interrupt` on a thread is often times better than having our own "cancellation" flag. `interrupt` changes the inner Thread state, and that state is checked by other Java native methods like `sleep`, `wait`, `BlockingQueue#put/take`, those methods will throw exceptions when the running thread is interrupted, avoiding unexpected blockings. (See [TestBrokenBlockingQueue.java](java/src/test/java/wiki/concurrency/TestBrokenBlockingQueue.java) and [TestBlockingQueue.java](java/src/test/java/wiki/concurrency/TestBlockingQueue.java).


### InterruptedException
When catching a `InterruptedException` a Task should take care to preserve the executing thread's interruption status. It should propagate the exception up or restore the interruption status by calling `Thread.currentThread().interrupt()`.


### Summary
> End-of-lifecycle issues for tasks, threads, services, and applications can add complexity to their design and implementation. Java does not provide a preemptive mechanism for cancelling activities or terminating threads. Instead, it provides a cooperative interruption mechanism that can be used to facilitate cancellation, but it is up to you to construct protocols for cancellation and use them consistently. Using FutureTask and the Executor framework simplifies building cancellable tasks and services.

## Chapter 8: Applying Thread Pools
Not all tasks are compatible with all execution policies: dependant tasks, tasks that are not thread-safe (run well on environments with no concurrency and badly on environments with concurrency), response time sensitive tasks (result on slow execution if the environment doesn't provide enough threads/liveness), tasks that use `ThreadLocal` (thread pools will reuse threads for different tasks).

> Thread pools work best when tasks are homogeneous and independent
Homogeneous: same/similar duration

**Thread starvation deadlock**: Deadlock occurs because task A is waiting for task B to complete, but task B is not allocated a thread because it's on the queue, and the queue doesn't move because task A is blocked, waiting for task B to complete

- using timed versions of methods that block/wait (like `Thread.join`, `Queue.put`, etc) is a good practice to avoid long running tasks to clog the queue

### Thread pool sizes
> Thread pool sizes should rarely be hard-coded; instead pool sizes should be provided by a configuration mechanism or computed dynamically by consulting Runtime.availableProcessors.

### ThreadPoolExecutor
Easy easy to configure and create an Executor:
```
    public ThreadPoolExecutor(int corePoolSize,
                              int maximumPoolSize,
                              long keepAliveTime,
                              TimeUnit unit,
                              BlockingQueue<Runnable> workQueue,
                              ThreadFactory threadFactory,
                              RejectedExecutionHandler handler) {
```

*Thread safety through thread confinement*: you get thread safety because your task never run concurrently (ie. single threaded environment)

> A SynchronousQueue is not really a queue at all, but a mechanism for managing handoffs between threads

#### Saturation Policy
Defines what happens when a bounded work queue is full. Java library implementations of `RejectedExecutionHandler` have a few of the most used policies: Discard, abort and run on callers thread.

#### Thread factories
One simple and good reason for using custom thread factories is to assign meaningful names to threads

```
public class MyThreadFactory implements ThreadFactory {
  private final String poolName;

  public MyThreadFactory(String poolName) {
    this.poolName = poolName;
  }

  public Thread newThread(Runnable runnable) {
    return new MyAppThread(runnable, poolName);
  }
}
```

## Chapter 10: Avoiding Liveness Hazards

### Lock ordering deadlock
> A program will be free of lock-ordering deadlocks if all threads acquire the locks they need in a fixed global order.

![Lock ordering deadlock example](https://learning.oreilly.com/library/view/java-concurrency-in/0321349601/graphics/ch10fig01.gif)

* Nested lock acquisitions can be dangerous
* Use **induced locking** to prevent deadlocks with nested acquisitions

> calling an alien method with a lock held is difficult to analyze and therefore risky.

> Calling a method with no locks held is called an open call [CPJ 2.4.1.3]

### Other liveness hazards

#### Starvation
Threads never get access to resources (ex.: CPU cycles) they need to proceed with the execution. Thread starvation may be a result of poorly configured thread priorities.

> Avoid the temptation to use thread priorities, since they increase platform dependence and can cause liveness problems. Most concurrent applications can use the default priority for all threads.

### Poor responsiveness
Threads are executing, but in a pace which is slower than desired. This can occur when one (or several) threads are consuming all CPU cycles, or when a thread is holding a lock for too long.

### Livelock
Threads are continuously executing but without making any real progress. Example: a thread processes items in a queue, items that fail processing are put back at the head of the queue, the process then tries to process the "poisoned" item again and fails, putting it back at the head of the queue. This cycles is repeated indefinitely, making the application unresponsive. 
