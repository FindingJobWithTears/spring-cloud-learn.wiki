# Hystrix

## 什么是 Hystrix？

​	在分布式环境中，许多服务的依赖项中的一些必然会出现失败。 Hystrix是一个通过添加延迟容忍和容错逻辑来帮助您控制这些分布式服务之间的交互。 通过隔离服务之间的访问点，阻止它们之间的层叠故障，并提供回退选项，所有这些都提高了系统的整体弹性。

## Hystrix用于什么的?

Hystrix 的设计目的如下:

- 通过第三方客户端库，从访问的依赖关系(通常是通过网络)对延迟和失败进行保护和控制
-  停止在一个复杂的分布式系统中的级联故障
- 在可能的情况下退回并优雅地降级
- 启用近实时监控、警报和操作控制

## Hystrix 解决了什么问题？

​	在复杂的分布式架构中，应用程序有几十个依赖关系，每个依赖关系在某一时刻都不可避免地会失败。 如果主机应用程序没有从这些外部故障中被隔离出来，那么它就有可能与它们一起崩溃。

​	例如，对于一个依赖于30个服务的应用程序，每个服务都有99.99% 的上传时间，下面是你可以期待的:

>$$ 99.99^{30} $$ = 99.7% 正常工作
>
>0.3%的失败率对应 1亿次请求中有3,000,000次失败
>
>2 + 小时停机 / 月，即使所有的依赖关系都不故障。

现实通常更糟糕。

​	即使所有依赖关系都运行良好，如果你不为整个系统提供工程师，那么即使是0.01%的故障率对几十个服务的每个服务的总影响也相当于一个月潜在的停机时间。



## Hystrix 使用

### Hello World!

```java
public class CommandHelloWorld extends HystrixCommand<String> {

    private final String name;

    public CommandHelloWorld(String name) {
        super(HystrixCommandGroupKey.Factory.asKey("ExampleGroup"));
        this.name = name;
    }

    @Override
    protected String run() {
        // a real example would do work like a network call here
        return "Hello " + name + "!";
    }
}
```

另外一种等效的写法

```java
public class CommandHelloWorld extends HystrixObservableCommand<String> {

    private final String name;

    public CommandHelloWorld(String name) {
        super(HystrixCommandGroupKey.Factory.asKey("ExampleGroup"));
        this.name = name;
    }

    @Override
    protected Observable<String> construct() {
        return Observable.create(new Observable.OnSubscribe<String>() {
            @Override
            public void call(Subscriber<? super String> observer) {
                try {
                    if (!observer.isUnsubscribed()) {
                        // a real example would do work like a network call here
                        observer.onNext("Hello");
                        observer.onNext(name + "!");
                        observer.onCompleted();
                    }
                } catch (Exception e) {
                    observer.onError(e);
                }
            }
         } ).subscribeOn(Schedulers.io());
    }
}
```

