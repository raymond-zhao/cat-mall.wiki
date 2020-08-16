## 在分布式环境下是如何解决Session共享问题的？

[Spring Session Documentation](https://docs.spring.io/spring-session/docs/2.3.0.RELEASE/reference/html5/#introduction)

### Session工作原理

![Session工作原理](https://tva1.sinaimg.cn/large/007S8ZIlly1ghsxy2b1vxj30ly0alt9n.jpg)

### Session共享问题

- 同一个服务，复制多份，Session不同步；
- 不同Session，Session不共享。

### Session共享问题解决方案



### Spring Session核心原理

```java
@Override
protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
    throws ServletException, IOException {
    // 包装原始请求对象
    request.setAttribute(SESSION_REPOSITORY_ATTR, this.sessionRepository);

    SessionRepositoryRequestWrapper wrappedRequest = new SessionRepositoryRequestWrapper(request, response);
    SessionRepositoryResponseWrapper wrappedResponse = new SessionRepositoryResponseWrapper(wrappedRequest,
                                                                                            response);

    try {
        // 包装后的对象应用到了后面的整个执行链
        filterChain.doFilter(wrappedRequest, wrappedResponse);
    }
    finally {
        wrappedRequest.commitSession();
    }
}
```



- `@EnableRedisHttpSession`注解中导入了`RedisHttpSessionConfiguration`类
  - 给容器中添加了一个组件：`SessionRepository` -> `RedisOperationsSessionRepository`，利用`Redis`来进行`Session`的增删改查等各种操作。
- `SessionRepositoryFilter`: `Session`存储过滤器，每个请求都必须经过`filter`
  - 创建的时候，自动从容器中获取`SessionRepository`
  - 原始的`request,response`都被包装成`SessionRepositoryRequestWrapper.SessionRepositoryResponseWrapper`
  - 使用装饰者模式进行包装

