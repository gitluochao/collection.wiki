1. ClassLoader 负责载入系统所有的Resource(Class,文件，来自网络的字节流)

2. jdk1.1 findSystemClass（） 在本地文件系统查找类文件，如果查找到了 就继续，查找不到就ClassNotFound

3. JDK1.2开始启用双亲委派模型 ClassLoader做了改进，所有系统的ClassLoader 组成一个树，ClassLoader在载入类文件时候先让parent寻找，
Parent找不到才自己找。
4. JVM 在启动的时候会产生三个类加载器，Bootstrap ClassLoader ,Extension ClassLoader ,App ClassLoader 其中Bootstrap 是由C++写的
负责加载lib下的类库，extension 负责加载lib/ext下的类库，App ClassLoader负责加载App 下的类库 

    Bootstrap      
       |  
    Extension      
       |  
      App  

 