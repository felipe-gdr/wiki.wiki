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