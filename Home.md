## Difference between _CyclicBarrier_ and _CountDownLatch_

1. A CountDownLatch can be used only once in a program(until its count reaches 0).
1. A CyclicBarrier can be used again and again once all the threads in barriers are released.


## The waiting threads wait at the CyclicBarrier until either:

1. The last thread arrives (calls await() )
1. The thread is interrupted by another thread (another thread calls its interrupt() method)
1. Another waiting thread is interrupted
1. Another waiting thread times out while waiting at the CyclicBarrier
1. The CyclicBarrier.reset() method is called by some external thread.
