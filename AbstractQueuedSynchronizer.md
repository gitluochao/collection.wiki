# AbstractQueuedSynchronizer 
   大部分的同步器基础类，用一个原子整数作为共享信号量，该类提供了一些protected方法改变state,就作为信号量的释放和获取
 
     /**
     * 等待队列的头
     * initialization, it is modified only via method setHead.  Note:
     * If head exists, its waitStatus is guaranteed not to be
     * CANCELLED.
     */
    private transient volatile Node head;

    /**
     * 等待队列的尾部
     * method enq to add new wait node.
     */
    private transient volatile Node tail;

    /**
     * 同步状态通过一个int类型的volatile
     */
    private volatile int state;

* <li> {@link #tryAcquire}

* <li> {@link #tryRelease}

* <li> {@link #tryAcquireShared}

* <li> {@link #tryReleaseShared}

* <li> {@link #isHeldExclusively}