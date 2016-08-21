# 可重入锁 Lock, java.io.Serializable
1. 可重入锁被最后一个成功获取到锁的线程持有，并且没有调用unlock解锁，当没有其他线程持有它时候，某个线程尝试去获取它lock就能成功，如果当前线程已经获取到该锁，再次尝试或可以立马返回成功，可以通过isHeldByCurrentThread判断是否由当前线程持有锁

1. 默认的构造方法，非公平锁
        /**
     * Creates an instance of {@code ReentrantLock}.
     * This is equivalent to using {@code ReentrantLock(false)}.
     */
    public ReentrantLock() {
        sync = new NonfairSync();
    }

2.  lock 方法
  
    public void lock() {
        sync.lock();
    }

3.非公平锁  
    /**
     * Sync object for non-fair locks
     */
    static final class NonfairSync extends Sync {
        private static final long serialVersionUID = 7316153563782823691L;

        /**
         * Performs lock.  Try immediate barge, backing up to normal
         * acquire on failure.
         */
        final void lock() {
            if (compareAndSetState(0, 1))
                //获得锁成功，设置锁获得线程是当前线程
                setExclusiveOwnerThread(Thread.currentThread());
            else
                //没有获取到，尝试等待
                acquire(1);
        }

        protected final boolean tryAcquire(int acquires) {
            return nonfairTryAcquire(acquires);
        }
    }
    
        /**
     * Atomically sets synchronization state to the given updated
     * value if the current state value equals the expected value.
     * This operation has memory semantics of a <tt>volatile</tt> read
     * and write.
     *
     * @param expect the expected value
     * @param update the new value
     * @return true if successful. False return indicates that the actual
     *         value was not equal to the expected value.
     */
    protected final boolean compareAndSetState(int expect, int update) {
        // See below for intrinsics setup to support this 
        //通过cas是指state状态 objectFieldOffset获取类的属性偏移量，通过             unsafe.compareAndSwapInt(this,stateOffset,expect,update)
        // stateOffset = unsafe.objectFieldOffset(AbstractQueuedSynchronizer.class.getDeclaredField("state"));
        return unsafe.compareAndSwapInt(this, stateOffset, expect, update);
    }
    
    /**
     * Acquires in exclusive mode, ignoring interrupts.  Implemented
     * by invoking at least once {@link #tryAcquire},
     * returning on success.  Otherwise the thread is queued, possibly
     * repeatedly blocking and unblocking, invoking {@link
     * #tryAcquire} until success.  This method can be used
     * to implement method {@link Lock#lock}.
     *
     * @param arg the acquire argument.  This value is conveyed to
     *        {@link #tryAcquire} but is otherwise uninterpreted and
     *        can represent anything you like.
     */
    public final void acquire(int arg) {
        //没有获取成功 就执行下一步addWaiter 非公平队列
        if (!tryAcquire(arg) &&
            acquireQueued(addWaiter(Node.EXCLUSIVE), arg))
            selfInterrupt();
    }
    
     final boolean nonfairTryAcquire(int acquires) {
            final Thread current = Thread.currentThread();
            int c = getState();
            //获取当前队列的state
            if (c == 0) {
                //double check 获取state并设置值为1 
                if (compareAndSetState(0, acquires)) {
                    setExclusiveOwnerThread(current);
                    return true;
                }
            }
            //如果获取线程和当前线程一直
            else if (current == getExclusiveOwnerThread()) {
                int nextc = c + acquires;
                if (nextc < 0) // overflow
                    throw new Error("Maximum lock count exceeded");
                //直接设置新的state值
                setState(nextc);
                return true;
            }
            //否则返回设置state失败
            return false;
        }
        
        /**
     * 为当前线程创建一个Node 通过固定的模式
     *
     * @param mode Node.EXCLUSIVE for exclusive, Node.SHARED for shared
     * @return the new node 
     */ 
    private Node addWaiter(Node mode) {
        //当前线程的等待节点
        Node node = new Node(Thread.currentThread(), mode);
        // Try the fast path of enq; backup to full enq on failure
        Node pred = tail; //等待队列的队尾
        
        if (pred != null) {
            node.prev = pred;
            if (compareAndSetTail(pred, node)) {
                pred.next = node;
                return node;
            }
        }
        enq(node);
        return node;
    }
    private Node enq(final Node node) {
        //队列为空的情况下 
        for (;;) {
            Node t = tail;
            //开始初始化队列
            if (t == null) { // Must initialize
              //    headOffset = unsafe.objectFieldOffset              (AbstractQueuedSynchronizer.class.getDeclaredField("head"));
                if (compareAndSetHead(new Node()))
                    tail = head;
            } else {
                node.prev = t;
                //设置队列尾 
                if (compareAndSetTail(t, node)) {
                    t.next = node;
                    return t;
                }
            }
        }
    }

    
    
    
    

