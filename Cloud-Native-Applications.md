Cloud Native 是一种应用开发风格，推荐在持续交付和价值驱动领域采用易于实现的开发方式。 12-factor Applications拥有相似的规则，其中开发实践与交付和运营目标保持一致，例如：通过使用声明式编程、管理和监控。 Spring Cloud提供了一系列的工具与特性来促进这些开发风格，其所有组件都采用分布式，并且非常易于使用。

Spring Cloud 的大部分特性都基于 Spring Boot，除此之外的大部分由Spring Cloud 提供的特性包含在两个库中：Spring Cloud Context 和 Spring Cloud Commons 。

- Spring Cloud Context为Spring Cloud应用程序的ApplicationContext提供了基础服务和特殊服务（bootstrap context，加密，刷新作用域和环境端点）。
- Spring Cloud Commons是一组常用的抽象类；并已在不同的Spring Cloud框架中实现（例如：Spring Cloud Netflix 和 Spring Cloud Consul）。
