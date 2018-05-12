### 总起
项目中集成Spring Cache和redis， 可以使用注解方式缓存方法返回或调用时清除缓存。 
框架集成到SC-Common中，并扩展Redis服务器配置，现可配置主服务器和从服务器。


spring boot 实战（干货）:https://blog.csdn.net/qq_27384769/article/details/79439844

分布式事务服务 DTS:https://blog.csdn.net/qq_27384769/article/details/79303744

### 1.配置主从服务器
在properties配置文件中配置，如下：
>从服务器

```properties
redis.slave.host=127.0.0.1
redis.slave.port=6379
redis.slave.timeout=10000

```
>主服务器

```properties
redis.master.host=127.0.0.1
redis.master.port=6380
redis.master.timeout=10000
```

### 2.使用注解
简单示例，如下

```java
@Service("testRedis")
@CacheConfig(cacheNames="order")
//配置类级别的存储名称，如此配置redis会存储一个名字为order~keys的zset集合，这集合包含所有类中方法存储在redis中的键值
//如果不配置在类级别，需要在@Cacheable和@CacheEvict中指定value值可到达同样效果
public class OrderServiceImpl{

	@Cacheable(key="#orderbean.id")//orderbean.id为名字为orderbean的参数的属性id的值为键
	public String getOrderById(OrderBean orderbean) {
	    return orderbean.getId()+Math.random();
	}
       
	@CacheEvict(key="#orderbean.id") //清除orderbean.id为名字为orderbean的参数的属性id的值为键的缓存
	public String deleteOrderById(OrderBean orderbean) {
	    return orderbean.getId()+Math.random();
	}

}
```

key中支持SpEL，语法示例：
<br/>根据参数名:#name
<br/>根据参数对象的属性：#orderbean.id
<br/>根据参数方法：#orderbean.toString()

查询zset包含的键值：
<br/> 1. 查看zset中的元素： zcard mycache~keys
<br/> 2. 输出0到1下标的值： zrange mycache~keys 0 1

更多请参考：https://docs.spring.io/spring/docs/current/spring-framework-reference/core.html#expressions
