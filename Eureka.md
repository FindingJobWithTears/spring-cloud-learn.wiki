# Eureka

## Service Discovery: Eureka Clients

​	服务发现是基于微服务的架构的关键原则之一。 试图手工配置每个客户端可能很难做到，而且可能很脆弱。 Eureka是 Netflix 服务发现服务器和客户端。 服务器可以配置和部署到高可用性，每个服务器都可以将注册服务复制到其他服务器上。

## 引入Eureka

```pom
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```



## 使用 Eureka 注册服务

​	当客户端使用 Eureka 注册时，它会提供关于自身的元数据ーー例如主机、端口、健康指标网址、主页和其他细节。  Eureka接收每个从属于某项服务的实例接收心跳信息。 如果心跳在可配置的时间表上失败，通常会从注册表中删除该实例。

​	在 classpath 上拥有`spring-cloud-starter-netflix-eureka-client`，应用程序会自动地在 Eureka 服务器上注册.

​	通过在**application.yml**中指定Eureka 服务器

```yml
eureka:
  client:
    serviceUrl:
      # 这是个有用的默认值
      defaultZone: http://localhost:8761/eureka/
```

​	默认的应用程序名称(即服务 ID): 虚拟主机和非安全端口(从`Environment`中获取)分别是`${spring.application.name}`和`${spring.application.name}` :`${server.port}`

​	在 classpath 上拥有`spring-cloud-starter-netflix-eureka-client`使得这个应用程序同时成为 Eureka 的"实例"和一个"客户端"

​	实例的行为由bootstrap.yml中`eureka.instance.*`下的配置属性驱动,但是推荐使用默认的配置只要应用有`spring.application.name`的值.

​	有关可配置选项的更多详细信息，请参见`EurekaInstanceConfigBean `和`EurekaClientConfigBean`类.

​	若要禁用 Eureka 发现客户端，可以设置`eureka.client.enabled=false`



## 对 Eureka 服务器进行身份验证

​	如果`eureka.client.serviceUrl.defaultZone`中内嵌凭证(如:`http://user:password@localhost:8761/eureka`),HTTP 基本身份验证就会自动添加到 Eureka 客户端。 对于更复杂的需求，可以创建一个`@bean` 类型的 `DiscoveryClientOptionalArgs`，并将 `ClientFilter` 实例注入其中，所有这些实例都应用于从客户端到服务器的调用。



## 状态页和健康指标

​	 Eureka 实例默认为 / info 和 / health 的状态页和健康指标，它们是 Spring Boot 执行器应用程序中有用端点的默认位置。 如果您使用非默认上下文路径或 servlet 路径(例如 `server.servletPath / custom`) ，即使是对于一个执行器应用程序，也需要更改这些路径。 下面的示例显示了两个设置的默认值:

​	**application.yml.**

```yml
eureka:
  instance:
    statusPageUrlPath: ${server.servletPath}/info
    healthCheckUrlPath: ${server.servletPath}/health
```



## 登记安全应用程式

如果你的应用程序希望通过 HTTPS 进行联系，你可以在 EurekaInstanceConfig 设置两个标志:

- `eureka.instance.[nonSecurePortEnabled]=[false]`
- `eureka.instance.[securePortEnabled]=[true]`

