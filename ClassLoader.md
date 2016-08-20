1. ClassLoader 负责载入系统所有的Resource(Class,文件，来自网络的字节流)

2. jdk1.1 findSystemClass（） 在本地文件系统查找类文件，如果查找到了 就继续，查找不到就ClassNotFound

3. JDK1.2开始启用双亲委派模型 ClassLoader做了改进，所有系统的ClassLoader 组成一个树，ClassLoader在载入类文件时候先让parent寻找，
Parent找不到才自己找。
4. JVM 在启动的时候会产生三个类加载器，Bootstrap ClassLoader ,Extension ClassLoader ,App ClassLoader 其中Bootstrap 是由C++写的
负责加载lib下的类库，extension 负责加载lib/ext下的类库，App ClassLoader负责加载ClassPath下的类库 

    Bootstrap      
       |  
    Extension      
       |  
      App  
5. 线程中的ClassLoader 每个执行线程都有一个ClassLoader，可以通过两种方法获得  

* ClassLoader.this.getClass.getClassLoader 获取到时静态的ClassLoader,可以被共用
* Thread.currentThread.getContextClassLoader()   获取到的是动态的ClassLoader ,这个ClassLoader就是执行这个线程的ClassLoader
* ClassLoader.getSystemClassLoader(); 在jvm中这个ClassLoader通常为App ClassLoader
web应用的ClassLoader

                Bootstrap
                  |
                System
                  |
                Common
                /    
            Catalina  Shared
                      /    
                   Webapp1  Webapp2 ... 
6. 在web应用中，ClassLoader比较特殊，先试图加载自己的类（ContextPath/WEB-INF/...中载入），如果没加载到，再去parent ClassLoader加载类 

* 对于web app 线程 他的ContextClassLoader 是WebAppClassLoader
* 对于tomcat Server线程  contextClassLoader是CatalinaClassLoader

``



 