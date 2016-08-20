* $0,$1,$2 $0代码的是this，$1代表方法参数的第一个参数、$2代表方法参数的第二个参数,以此类推，$N代表是方法参数的第N个。例如：
* $args An array of parameters ,Type type of $args is Object[]
* $$ The 实际参数类型 ，m($$) is equivalment to m($1,$2,$3)
* $r 返回结果类型 ，用于类型转换
* $cflow意思为控制流（control flow），是一个只读的变量，值为一个方法调用的深度。例如：
//原方法
int fact(int n) {
    if (n <= 1)
        return n;
    else
        return n * fact(n - 1);
}

//javassist调用
CtMethod cm = ...;
//这里代表使用了cflow
cm.useCflow("fact");
//这里用了cflow，说明当深度为0的时候，就是开始当第一次调用fact的方法的时候，打印方法的第一个参数
cm.insertBefore("if ($cflow(fact) == 0)"
              + "    System.out.println(\"fact \" + $1);"); 
* $w 代表一个包装类型。主要用在转型上。比如：Integer i = ($w)5; 如果该类型不是基本类型，则会忽略。
* $sig 方法参数的类型（class）数组，数组顺序为参数的顺序
* $_ 方法的返回值的类型，主要用在类型转换上
* $class 指的是this的类型，也就是$0类型


***


addCatch() 指的是在方法中加入try catch 块，需要主要的是，必须在插入的代码中，加入return 值。$e代表 异常值。比如：

    CtMethod m = ...;
    CtClass etype = ClassPool.getDefault().get("java.io.IOException");
    m.addCatch("{ System.out.println($e); throw $e; }", etype);
    实际代码如下：
    try {
        the original method body
    }
    catch (java.io.IOException e) {
        System.out.println(e);
        throw e;
    }
