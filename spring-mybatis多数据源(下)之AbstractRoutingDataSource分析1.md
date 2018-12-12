


#### 概要

通常情况下项目只会使用单数据源,而且spring默认支持单个数据源,但很多场景下不得不使用到多数据源
   - 项目对接多个数据库
   - 读写分离
   - 分库分表等

而笔者对应的场景就是对接多个数据库,在目前的项目中需要接入的数据源多达12个,本篇文章主要是针对笔者项目中的个人实践以及对网上优秀博客分析做一个汇总学习。

#### AbstractRoutingDataSource

`AbstractRoutingDataSource` 是 `spring` 中 `jdbc`提供的对多数据源支持,通过 `AbstractRoutingDataSource` 可以让用户实现自定义数据源的选择,`AbstractRoutingDataSource`的关键成员变量如下:

```java
//org.springframework.jdbc.datasource.lookup.AbstractRoutingDataSource
public abstract class AbstractRoutingDataSource extends AbstractDataSource implements InitializingBean {
    @Nullable
    private Map<Object, Object> targetDataSources;//外部传入目标数据源集合
    @Nullable
    private Object defaultTargetDataSource;//外部传入默认数据源
    private boolean lenientFallback = true;
    private DataSourceLookup dataSourceLookup = new JndiDataSourceLookup();
    @Nullable
    private Map<Object, DataSource> resolvedDataSources;//根据外部传入设置的对应数据源集合
    @Nullable
    private DataSource resolvedDefaultDataSource;// 根据外部传入的默认数据源,设置的对应默认数据源
      .......
}
```

 > 主要成员变量讲解

- `targetDataSources` 该属性被用来维护项目中多个数据源
- `defaultTargetDataSource` 设置的默认数据源,当选择的数据源不存在或者key为空时使用
- `lenientFallback` 默认为true，无需修改,
- `dataSourceLookup`:查找数据源的名称


### 主要方法讲解



> 获取链接`Connection`

```java

    @Override
    public Connection getConnection() throws SQLException {//无参链接
        return determineTargetDataSource().getConnection();
    }
    @Override
    public Connection getConnection(String username, String password) throws SQLException {//带用户名和密码的连接
        return determineTargetDataSource().getConnection(username, password);
    }
```

- 获取数据库连接 `Connection` 的时候必须使用的两个方法` getConnection` 和 `getConnection(String username, String password) ` 
- 如何获取数据源则需要通过 `determineTargetDataSource` 来实现

>   determineTargetDataSource 方法分析

``` java

    protected DataSource determineTargetDataSource() {
        Assert.notNull(this.resolvedDataSources, "DataSource router not initialized");//(1)
        Object lookupKey = determineCurrentLookupKey();//(2)
        DataSource dataSource = this.resolvedDataSources.get(lookupKey);//(3)
        if (dataSource == null && (this.lenientFallback || lookupKey == null)) {//(4)
            dataSource = this.resolvedDefaultDataSource;
        }
        if (dataSource == null) {
            throw new IllegalStateException("Cannot determine target DataSource for lookup key [" + lookupKey + "]");
        }
        return dataSource;
    }
```


 
- 第一步 判断数据源集合是否为空,为空则抛异常
- 第二步 获取数据源的key拿到数据源的key值
- 第三步 根据key值从`resolvedDataSources`的数据源中读取key对应的数据源DataSource实例
- 第四步 如果数据源为空,`lenientFallback`为true或者当`key`值为空的时候将数据源切换到默认数据源

>  `afterPropertiesSet` 数据源的载入入口

   查看`AbstractRoutingDataSource`类的时候,我们能很清楚的看到该类实现了一个`InitializingBean`接口,了解`spring`的都知道,在`spring`进行初始化时有三个扩展点,能够对bean进行不同的定制化处理分别是`Aware`，`BeanPostProcessor`以及这里提到的`InitializingBean`

```java
public interface InitializingBean {
    void afterPropertiesSet() throws Exception;
}
```
  - 在这里进行设置数据源操作`InitializingBean#afterPropertiesSet` 就是载入数据源的主角。

  - `afterPropertiesSet`在`AbstractRoutingDataSource`的使用

```java
@Override
    public void afterPropertiesSet() {
        if (this.targetDataSources == null) {//(1)
            throw new IllegalArgumentException("Property 'targetDataSources' is required");
        }
        this.resolvedDataSources = new HashMap<>(this.targetDataSources.size());
        this.targetDataSources.forEach((key, value) -> {
            Object lookupKey = resolveSpecifiedLookupKey(key);
            DataSource dataSource = resolveSpecifiedDataSource(value);
            this.resolvedDataSources.put(lookupKey, dataSource);
        });//(2）
        if (this.defaultTargetDataSource != null) {//(3)
            this.resolvedDefaultDataSource = resolveSpecifiedDataSource(this.defaultTargetDataSource);
        }
    }
```

- 第一步 判定初始化配置的目标数据源集合 `targetDataSources` 是否为空,如果为空则抛异常
- 第二步 将目标数据源`targetDataSources` 根据各数据源的key值 `lookupKey` 放置到 `resolvedDataSources` 中
- 第三步,如果配置中的数据源 `defaultTargetDataSource ` 不为空,则将`resolvedDefaultDataSource` 赋值为`defaultTargetDataSource`对应的数据源

### 参考链接

[spring形式](https://www.cnblogs.com/digdeep/p/4512368.html)

[参考](https://www.cnblogs.com/java-zhao/p/5413845.html)

[新版本--待学习](https://github.com/rebysfu/AtomikosDataSource)

[源码分析](https://juejin.im/entry/58ba32108ac24708f2efc924)

[源码分析](https://my.oschina.net/thinwonton/blog/2962391)

[源码分析](https://www.lvbby.com/p/md/18112109555310711d0006)














