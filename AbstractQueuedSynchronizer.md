# AbstractQueuedSynchronizer 
   大部分的同步器基础类，用一个原子整数作为共享信号量，该类提供了一些protected方法改变state,就作为信号量的释放和获取

* <li> {@link #tryAcquire}

* <li> {@link #tryRelease}

* <li> {@link #tryAcquireShared}

* <li> {@link #tryReleaseShared}

* <li> {@link #isHeldExclusively}