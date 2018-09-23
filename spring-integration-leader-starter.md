# spring-integration-leader-starter


## Zookeeper

### Installation
Use a spring-boot autoconfiguration aware module such as the following:

```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-zookeeper-core</artifactId>
</dependency>
```
... or manually define a bean that creates the `CuratorFramework`: 

```java
@Configuration
public class MyZookeeperConfiguration {

   @Bean
   CuratorFrameworkFactoryBean curatorFramework() {
       return new CuratorFrameworkFactoryBean("localhost:2181");
   }

}
```

## Hazelcast

## Lock-Registry