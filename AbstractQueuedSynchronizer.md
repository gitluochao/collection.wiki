# AbstractQueuedSynchronizer 
   大部分的同步器基础类，用一个原子整数作为共享信号量，该类提供了一些protected方法改变state,就作为信号量的释放和获取,AbstractQueuedSynchronizer  不会实现任何同步接口，支持两种模式，exclusive,shared mode。对于exclusive 模式，当lock被某个线程持有的时候，其他线程是无法获取lock成功的。
 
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
## 用AbstractQueuedSynchronizer 作为基类实现锁需要实现以下方法。
* <li> {@link #tryAcquire}  //可能阻塞线程，线程入队进入等待队列

* <li> {@link #tryRelease}

* <li> {@link #tryAcquireShared}

* <li> {@link #tryReleaseShared}

* <li> {@link #isHeldExclusively}

## share mode 
