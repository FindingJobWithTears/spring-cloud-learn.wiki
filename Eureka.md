# Eureka 
[Spring Cloud version Finchley.SR1](http://cloud.spring.io/spring-cloud-static/Finchley.SR1/)
# Service Discovery: Eureka Clients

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

## 健康检查

​	默认情况下，Eureka 使用客户端的心跳来判断一个客户是否已经启动。 除非另有说明，否则"发现客户端"不会按照 springboot actuator传播应用程序当前的健康检查状态。因此，在成功注册后，Eureka 总是宣布该应用程序处于"UP"状态。这种行为可以通过启动Eureka的健康检查来改变，这将会向 Eureka 传播应用程序的状态。这样,其他所有应用程序都不会将流量发送到其他“UP”状态的应用程序。

**application.yml**

```yml
eureka:
  client:
    healthcheck:
      enabled: true
```

> ​	Eureka.client.health.enabled 只有在application.yml中才能设置 true。 在 bootstrap.yml 中设置值会导致不良的副作用，比如在 Eureka 注册，并且是未知状态。



## Eureka 对实例和客户端的元数据

​	有标准的元数据用于信息，比如主机名、 IP 地址、端口号、状态页和健康检查。 这些服务在服务注册表中发布，clients可以直接联系服务。 额外的元数据可以添加到 `eureka.instance.metadataMap` 中的实例注册，远程客户端可以访问这些元数据。 一般来说，额外的元数据不会改变客户端的行为，除非客户了解元数据的含义。

后续才有详细说明.



## 更改 Eureka 实例 ID

一个 Eureka 实例的注册 ID 与其主机名相等(也就是说，每个主机只有一个服务)。 Spring Cloud Eureka 提供了一个合理的默认值，定义如下:

`	${spring.cloud.client.hostname}:${spring.application.name}:${spring.application.instance_id:${server.port}}}`

通过使用 Spring Cloud，可以在 `eureka.instance.instanceId` 中提供一个唯一标识符来覆盖这个值.

**application.yml**

```yml
eureka:
  instance:
    instanceId: ${spring.application.name}:${vcap.application.instance_id:${spring.application.instance_id:${random.value}}}
```



## 使用 EurekaClient

​	一旦你有了一个客户端的应用程序，你就可以用它来发现 Eureka 服务器上的服务实例。 一种方法是使用本地 `com.netflix.discovery.EurekaClient` (相对于 Spring Cloud DiscoveryClient)

```java
@Autowired
private EurekaClient discoveryClient;

public String serviceUrl() {
    InstanceInfo instance = discoveryClient.getNextServerFromEureka("STORES", false);
    return instance.getHomePageUrl();
}
```

>  不要使用@postconstruct 方法中的 EurekaClient，也不要使用@scheduled 方法(或者任何尚未启动 ApplicationContext 的地方)。



## 登记服务为何如此缓慢？

作为一个实例，还包括对注册表的周期性心跳(通过客户端的 `serviceUrl`) ，默认持续时间为30秒。 在实例、服务器和客户机在本地缓存中都有相同的元数据(因此可能需要3次心跳)。 可以通过设置 `eureka.instance.leaseRenewalIntervalInSeconds` 来更改周期。 将其设置为低于30的值将加速客户端连接到其他服务的过程。 在生产过程中，最好还是坚持默认，因为服务器的内部计算作出更新周期作了假设。



## 区域

​	如果您已经在多个区域部署了 Eureka 的客户端，那么您可能更希望这些客户在尝试在另一个区域的服务之前使用同一区域内的服务。 要建立这个功能，你需要正确地配置你的 Eureka 客户端。

​	首先，你需要确保你的 Eureka 服务器被部署到每个区域，并且他们是彼此的同伴.

接下来，你需要告诉 Eureka 你所服务的区域。 你可以通过使用 metadataMap 属性来实现。 例如，如果服务1被部署到区域1和区域2，你需要在服务1中设置以下 Eureka 属性:

```yml
eureka.instance.metadataMap.zone = zone1
eureka.client.preferSameZoneEureka = true
```

------



# Service Discovery: Eureka Server

本节描述如何建立一个 Eureka 服务器

## 引入Eureka Server

```pom
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```



## 如何运行 Eureka 服务器

下面的例子展示了 Eureka 的最小服务器:

```java
@SpringBootApplication
@EnableEurekaServer
public class Application {

    public static void main(String[] args) {
        new SpringApplicationBuilder(Application.class).web(true).run(args);
    }

}
```

服务器有一个主页，有一个`/eureka/*`用于查看 Eureka 功能的用户界面和 HTTP API 端点。

> 使用gradle 可能会有依赖的问题



## High Availability, Zones and Regions

​	Eureka 服务器没有后端存储，但注册表中的服务实例都必须发送心跳来保持他们的注册最新(所以这可以在内存中进行)。 客户端还有一个 Eureka 注册的内存缓存(这样他们就不必每次向服务请求访问注册表)。

​	默认情况下，Eureka 的每个服务器都是 Eureka 的客户端，并且需要(至少一个)服务 URL 来定位一个 对等实体。 如果你不提供它，服务也可以运行和工作，但它填充的日志会有许多噪音，而且不能够在对等实体中注册。

​	 Zones and Regions 参看Ribbon文档



## 独立模式

​	客户端和服务器的两份缓存和心跳检测的组合使一个独立模式下的 Eureka 服务器对失败相当有弹性.只要存在某种监视器或弹性运行时(如 Cloud Foundry)保持它的活力。 在独立模式下，您可能更倾向于关闭客户端行为，这样它就不会一直尝试抓取服务器注册表来更新缓存。

​	下面的配置是如果关闭客户端的功能.

**application.yml**

```yml
server:
  port: 8761

eureka:
  instance:
    hostname: localhost
  client:
    registerWithEureka: false
    fetchRegistry: false
    serviceUrl:
      defaultZone: http://${eureka.instance.hostname}:${server.port}/eureka/
```

注意，在独立模式中,serviceUrl 指向与本地实例相同的主机。



## 同伴意识

​	通过运行多个实例并要求他们相互注册，Eureka 可以变得更有弹性，更可用。

​	配置两台同行感知 Eureka 服务器:

**application.yml**

```pom
# 1
spring:
  profiles: peer1
eureka:
  instance:
    hostname: peer1
  client:
    serviceUrl:
      defaultZone: http://peer2/eureka/
```

**application.yml** (另一个)

```yml
# 2
spring:
  profiles: peer2
eureka:
  instance:
    hostname: peer2
  client:
    serviceUrl:
      defaultZone: http://peer1/eureka/
```

​	在前面的例子中，我们有一个 YAML 文件，它可以在两个主机上运行相同的服务器(`peer1`和 `peer2`) ，在不同的 Spring 配置文件中运行它。 您可以使用这个配置来测试单个主机上的对等意识(在生产中这样做没有多大价值) ,通过操作 `/etc/hosts`来解析主机名。事实上，`eureka.instance.hostname` 如果运行在一台知道自己主机名的机器上(默认情况下，它是通过 `java.net.InetAddress`查找的) ，则不需要主机名。

​	您可以向一个系统添加多个节点，并且，只要它们都至少有一边是相互连接的，它们就会在自己之间同步注册。 如果`peer`在物理上分离(在数据中心或多个数据中心之间) ，那么系统原则上可以在"脑裂"类型的故障中存活。

## 何时更改 IP 地址

​	在某些情况下，Eureka 最好是发送服务的 IP 地址而不是主机名。 设置 `eureka.instance.preferIpAddress `为 `true` 当应用程序注册 eureka 时，它使用 IP 地址而不是主机名。

> 如果主机名不能用 Java 来确定，那么 IP 地址就会被发送到 Eureka。 只有通过设置 `eureka.instance.hostname` 属性来设置主机名。 您可以在运行时使用环境变量(例如 `eureka.instance.hostname=${ HOST_name }`在运行时设置您的主机名。



## 保护 Eureka 服务器

引入springsecurity,springsecurity要求每次向应用程序发送一个有效的 CSRF 令牌。 Eureka的客户通常不会拥有一个有效的跨站点请求伪造(CSRF)令牌，您需要禁用 / Eureka / * * 终结点的这个要求。

配置

```java
@EnableWebSecurity
class WebSecurityConfig extends WebSecurityConfigurerAdapter {

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.csrf().ignoringAntMatchers("/eureka/**");
        super.configure(http);
    }
}
```

