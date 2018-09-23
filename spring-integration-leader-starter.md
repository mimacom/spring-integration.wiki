# Installation and Configuration
Add the following module as a dependency:

```xml
<dependency>
   <groupId>com.mimacom.spring</groupId>
   <artifactId>spring-integration-leader-starter</artifactId>
   <version>xxx</version>
</dependency>
```

## Zookeeper based Leader-Election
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

## Hazelcast based Leader-Election
TODO

## Lock-Registry based Leader-Election
TODO

# Usage

## Leader Aware Integration Endpoints 
You can define that some of your integration endpoints become "leader-aware" by declaring their endpoint bean name in your spring configuration file. The configured Endpoints are then not going to "autostart" on startup instead they wait until the application has become the leader (`org.springframework.integration.leader.event.OnGrantedEvent`)  and if so the Endpoints are started. Visa-verca if the application's leadship has been revoked (`org.springframework.integration.leader.event.OnRevokedEvent`) the configured Endpoints are then gracefully stopped.

Example:

```java
@Configuration
public class FlowExampleConfig {

    private static final Logger LOGGER = LoggerFactory.getLogger(FlowExampleConfig.class);

    private static final String POLLER_BEAN_NAME = "sample-polling-endpoint";

    @Bean
    IntegrationFlow sampleIntegrationFlow() {
        return IntegrationFlows
                .from(() -> UUID.randomUUID().toString(), c -> c
                        .id(POLLER_BEAN_NAME)
                        .poller(p -> p.fixedDelay(1000))
                        .autoStartup(true))
                .handle((GenericHandler<String>) (payload, headers) -> {
                    LOGGER.info("Handle Message: {}", payload);
                    return null;
                })
                .get();
    }
}
```

In your `application.[yml|property]` define the endpoint-bean-id in the property key: `spring-integration.leader-aware.endpoints`

```yml
spring-integration:
  leader-aware:
    endpoints: sample-polling-endpoint
```

In the above example if we'd start multipe instances of the application only one - the leader - executes the `sampleIntegrationFlow` since it's endpoint's poller `sample-polling-endpoint` has been started once it received the Leader `OnGrantedEvent`.

## Health Endpoint
A simple Health Indicator is created that show whether the current application instance is the leader. You can disable the health indicator like any actuator based health indicator in your `application.[yml|property]` using the key: `management.health.leader.enabled`

```yml
management:
  health:
    leader:
      enabled: false
```


