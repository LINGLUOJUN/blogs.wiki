


#### 概述

spring容器初始化的时候，检测当前bean是否实现了Aware接口，当实现了该接口则通过set方法将相应的参数设置给该bean,亦即，该bean就从Spring容器取得相应的资源


> Aware接口定义


```java

public interface Aware {

}
```

> 特点

- 实现了该接口的bean具备被Spring容器通知(通知的方式采用回调)的能力
- 顶级Aware接口是一个空接口,具体的方法签名由各子接口来定义，且该接口通常只有一个接受单参数的set方法
   命名规则 set+去掉接口名中的Aware后缀，即:接口XxxAware对应(setXxxAware),例如：ApplicationContextAware（setApplicationContext）

> 关于激活Aware

AbstractAutowireCapableBeanFactory#invokeAwareMethods(final string beanName,final Object bean)
- 主要作用：设置beanName,beanClassLoader,BeanFactory



