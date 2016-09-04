# Thread implements Runable
1. 每个线程都有一个优先级，拥有高优先级的线程将在低优先级线程之前执行
2. 每个线程都可以标志位deamon线程
3. 在某个线程中创建的线程，新的线程优先级和创建它的线程一样
4. 只有守护线程才能直接创建默认的守护线程
5. 每个线程都有自己的名字

守护线程和用户线程的区别在于：守护线程依赖于创建它的线程，而用户线程则不依赖。举个简单的例子：如果在main线程中创建了一个守护线程，当main方法运行完毕之后，守护线程也会随着消亡。而用户线程则不会，用户线程会一直运行直到其运行完毕。在JVM中，像垃圾收集器线程就是守护线程。

## 创建线程的方式
1. 继承Thread，overrider run方法并且调用start方法
2. 定义一个方法实现Runable接口，实现run方法，传给new Thread(r).start()

    private static native void registerNatives();
    static {
        registerNatives();
    }
    
    private char        name[];
    private int         priority;
    private Thread      threadQ;
    private long        eetop;

    
    private boolean     single_step;

    //是否是守护线程
    private boolean     daemon = false;

   
    private boolean     stillborn = false;

    //执行Runable
    private Runnable target;

    //所属线程组
    private ThreadGroup group;

    //线程的类加载器
    private ClassLoader contextClassLoader;


    private AccessControlContext inheritedAccessControlContext;

    
    private static int threadInitNumber;
    private static synchronized int nextThreadNum() {
        return threadInitNumber++;
    }


    ThreadLocal.ThreadLocalMap threadLocals = null;

    ThreadLocal.ThreadLocalMap inheritableThreadLocals = null;

    private long stackSize;

    private long nativeParkEventPointer;


    private long tid;


    private static long threadSeqNumber;



    private volatile int threadStatus = 0;


    private static synchronized long nextThreadID() {
        return ++threadSeqNumber;
    }


    volatile Object parkBlocker;

    private volatile Interruptible blocker;
    private final Object blockerLock = new Object();


    void blockedOn(Interruptible b) {
        synchronized (blockerLock) {
            blocker = b;
        }
    }

