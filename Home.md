# 实现原理
## 缓存的选择
- 一级缓存：Caffeine是一个一个高性能的 Java 缓存库；使用 Window TinyLfu 回收策略，提供了一个近乎最佳的命中率[Caffeine 缓存详解](http://www.jianshu.com/p/9a80c662dac4)。优点数据就在应用内存所以速度快。缺点受应用内存的限制，所以容量有限；没有持久化，重启服务后缓存数据会丢失；在分布式环境下缓存数据数据无法同步；
- 二级缓存：redis是一高性能、高可用的key-value数据库，支持多种数据类型，支持集群，和应用服务器分开部署易于横向扩展。优点支持多种数据类型，扩容方便；有持久化，重启应用服务器缓存数据不会丢失；他是一个集中式缓存，不存在在应用服务器之间同步数据的问题。缺点每次都需要访问redis存在IO浪费的情况。

我们可以发现Caffeine和Redis的优缺点正好相反，所以他们可以有效的互补。

## 数据读取流程
![数据读取流程.jpg](http://upload-images.jianshu.io/upload_images/6464086-f7086aff3fc77040.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 数据删除流程
![数据删除流程.jpg](http://upload-images.jianshu.io/upload_images/6464086-d12c100cf0c35c7c.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## Cache接口
主要是实现对缓存的操作，如增删查等。
```java
public interface Cache {

    String getName();

    Object getNativeCache();

    Object get(Object key);

    <T> T get(Object key, Class<T> type);

    <T> T get(Object key, Callable<T> valueLoader);

    void put(Object key, Object value);

    Object putIfAbsent(Object key, Object value);

    void evict(Object key);

    void clear();
}
```

## CacheManager接口
根据缓存名称来管理Cache，核心方法就是通过缓存名称获取Cache。
```java
public interface CacheManager {

    Collection<Cache> getCache(String name);

    Cache getCache(String name, LayeringCacheSetting layeringCacheSetting);

    Collection<String> getCacheNames();

}

Cache容器使用ConcurrentMap<String, ConcurrentMap<String, Cache>> 数据结构，以此来满足同一个缓存名称可以支持不同的缓存过期时间配置。外层key就是缓存名称，内层key是"一级缓存有效时间-二级缓存有效时间-二级缓存自动刷新时间
"缓存时间全部转换成毫秒值，如"1111-2222-3333"。
```
通过上面的两个接口我的大致思路是，写一个LayeringCache来实现Cache接口，LayeringCache类中集成对Caffeine和redis的操作。

## 基于AOP对注解方法进行拦截并查询缓存
详情请看LayeringAspect。

## 基于redis pub/sub 实现一级缓存的同步删除
详情请看RedisMessageListener

# 缓存的监控和统计
简单思路就是缓存的命中和未命中使用LongAdder先暂存到内存，在通过定时任务同步到redis，并重置LongAdde，集中计算缓存的命中率等。监控统计API直接获取redis中的统计数据做展示分析。

因为可能是集群环境，为了保证数据准确性在同步数据到redis的时候需要加一个分布式锁。

# 作者信息

作者博客：https://www.jianshu.com/u/4e6e80b98daa

作者邮箱： xiaolyuh@163.com  

github 地址：https://github.com/xiaolyuh/layering-cache


# 捐赠
项目的发展离不开你的支持，请作者喝杯咖啡吧！

![微信.png](https://upload-images.jianshu.io/upload_images/6464086-553feada56e87976.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![支付宝.png](https://upload-images.jianshu.io/upload_images/6464086-b5931fed21a137c6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![扫描领支付宝红包.png](https://upload-images.jianshu.io/upload_images/6464086-4c07fc47862dab24.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)