# Installation and Configuration
Add the following module as a dependency:

```xml
<dependency>
   <groupId>com.mimacom.spring</groupId>
   <artifactId>spring-integration-leader-starter</artifactId>
   <version>xxx</version>
</dependency>
```

## Leader Election Provides
spring-integration-leader-starter` is only going to configure itself if one of the following technologies is available and configured
* Zookeeper 
* Hazelcast
* Lock-Registry

> Info: If multiple of the mentioned providers are configured then the first one wins  (as ordered as in the list above). However you can explicitly disable a certain provided using the following property: `spring-integration.leader.<provider>.enabled=false`. `provider` can be 'zookeeper' or 'hazelcast'

### Zookeeper based Leader-Election

Add the following dependency to your project:

```xml
<dependency>
    <groupId>org.springframework.integration</groupId>
    <artifactId>spring-integration-zookeeper</artifactId>
</dependency>
```

Provide a `CuratorFramework` bean by using a spring-boot auto-configuration aware module such as the following:

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-zookeeper-core</artifactId>
</dependency>
```
... or manually define the bean 

```java
@Configuration
public class MyZookeeperConfiguration {

   @Bean
   CuratorFrameworkFactoryBean curatorFramework() {
       return new CuratorFrameworkFactoryBean("localhost:2181");
   }

}
```
> `CuratorFrameworkFactoryBean `is part of the `spring-integration-zookeeper` module

### Hazelcast based Leader-Election

Add the following dependency to your project:

```xml
<dependency>
    <groupId>org.springframework.integration</groupId>
    <artifactId>spring-integration-hazelcast</artifactId>
</dependency>
```


Provide a `HazelcastInstance` by defining it manually or let the `HazelcastAutoConfiguration` from the `spring-boot-autoconfigure` module define it for you.


### Lock-Registry based Leader-Election
Provide a `LockRegistryLeaderInitiator` 

Example based on a `JdbcLockRegistry`

```java
@Configuration
class JdbcLockRegistryConfiguration {

	private final DataSource dataSource;

	JdbcLockRegistryConfiguration(DataSource dataSource) {
		this.dataSource = dataSource;
	}

	@Bean
	public DefaultLockRepository lockRepository() {
		return new DefaultLockRepository(this.dataSource);
	}

	@Bean
	public LockRegistry lockRegistry() {
		return new JdbcLockRegistry(this.lockRepository());
	}

	@Bean
	public LockRegistryLeaderInitiator leaderInitiator() {
		LockRegistryLeaderInitiator lockRegistryLeaderInitiator = new LockRegistryLeaderInitiator(this.lockRegistry());
		lockRegistryLeaderInitiator.start();
		return lockRegistryLeaderInitiator;
	}

 }
```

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

In your `application.[yml|property]` define the endpoint-bean-id in the key: `spring-integration.leader-aware.endpoints`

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


