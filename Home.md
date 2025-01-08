### Difference between `CyclicBarrier` and `CountDownLatch`

| **Criterion**             | **CyclicBarrier**                                  | **CountDownLatch**                      |
|---------------------------|---------------------------------------------------|-----------------------------------------|
| **Reusable**              | Yes                                               | No                                      |
| **Primary Use Case**      | Synchronizing threads at multiple points.         | Waiting for tasks to finish.           |
| **Reset Capability**      | Yes (via `reset()` method).                       | No                                      |
| **Typical Context**       | Multiple phases or steps in thread processing.    | One-time task synchronization.         |


### The waiting threads wait at the CyclicBarrier until either:

1. The last thread arrives (calls await() )
1. The thread is interrupted by another thread (another thread calls its interrupt() method)
1. Another waiting thread is interrupted
1. Another waiting thread times out while waiting at the CyclicBarrier
1. The CyclicBarrier.reset() method is called by some external thread.
