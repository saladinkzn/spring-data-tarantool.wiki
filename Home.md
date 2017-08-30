## Tarantool 

[Tarantool](http://tarantool.org) is a Lua application server integrated with a database management system. 

Spring Data Tarantool tries to bring Spring Data expirience when dealing with Tarantool from Spring Applications. It offers high-level abstraction for interacting with store, free the user from dealing with low-level client concepts.

### Tarantool requirements
Spring Data Tarantool is built on top of tarantool/tarantool-java version 1.7.1 so it requires Tarantool Server version 1.7 and above. Tarantool can be installed in various ways described [here](https://tarantool.org/download.html)

### Connecting to tarantool 
TarantoolClient is used behind the scene so it should be configured before starting e.g.:

```java
        @Bean
        @Autowired
        public TarantoolClient tarantoolClient(
            SocketChannelProvider socketChannelProvider
        ) {
            final TarantoolClientConfig config = new TarantoolClientConfig();
            config.username = "guest";
            config.initTimeoutMillis = 5000;
            config.writeTimeoutMillis = 5000;
            return new TarantoolClientImpl(socketChannelProvider, config);
        }

        @Bean
        public SocketChannelProvider socketChannelProvider() {
            return new SimpleSocketChannelProvider("localhost", 3301);
        }

        @Bean
        @Autowired
        public TarantoolClientOps<Integer, List<?>, Object, List<?>> tarantoolSyncOps(
            TarantoolClient tarantoolClient
        ) {
            return tarantoolClient.syncOps();
        }
```

Of course, you can use custom `SocketChannelProvider` that support retries but for simple usage pattern you can stay with `SimpleSocketChanelProvider`

## Tarantool repositories

Working with Tarantool repositories allow user to convert and store domain object in Tarantool spaces.

### Usage
To access domain entities stored in Tarantool you can use repository support.

_Sample Entity_
```java
@KeySpace("user")
public class User {
    @Id
    @Tuple(index = 0)
    public long id;
    @Tuple(index = 1)
    public String name;
}
```
As you can see we need to add some annotations to Pojo to make Spring Data Tarantool store it in database. `@KeySpace` annotation configures name of space in which entity would be stored. `@Id` annotation defines field that stores keys. @Tuple annotation allows to specify property order in tuple.

**NOTE** It's responsibility of user to create space and supply correct @Id index.

Now we need to define a repository interface.
```java
public interface UserRepository extends CrudRepository<Person, Long> {

}
```

As our repository extends CrudRepository it provides basic CRUD and finder operations. The thing we need in between to glue things together is the according Spring configuration.

__Java config for Tarantool repositories__
```java
@Configuration
@EnableTarantoolRepositories
public class AplicationConfig {
        @Bean
        @Autowired
        public TarantoolClient tarantoolClient(
            SocketChannelProvider socketChannelProvider
        ) {
            final TarantoolClientConfig config = new TarantoolClientConfig();
            config.username = "guest";
            config.initTimeoutMillis = 5000;
            config.writeTimeoutMillis = 5000;
            return new TarantoolClientImpl(socketChannelProvider, config);
        }

        @Bean
        public SocketChannelProvider socketChannelProvider(
        ) {
            return new SimpleSocketChannelProvider("localhost", 3301);
        }

        @Bean
        @Autowired
        public TarantoolClientOps<Integer, List<?>, Object, List<?>> tarantoolSyncOps(
            TarantoolClient tarantoolClient
        ) {
            return tarantoolClient.syncOps();
        }
}
```

Given the setup above we can go on and inject `UserRepository` into our components.

__Access to User Entities__
```java
@Autowired UserRepository repo;

public void basicCrudOperations() {
   User user = new User(123L, "John Doe");
   repo.save(user);
   
   repo.findOne(user.getId());

   repo.count();

   repo.delete(user);
}
```

### Queries and Query Methods

Query methods allow automatic derivation of simple finder queries from the method name.

```java
public interface PersonRepository extends CrudRepository<User, Long> {

  List<User> findByName(String name);
}
```

**NOTE** Only properties mapped with @Index are supported 

**NOTE** It's user responsibility to create index for this field

**NOTE** Or and And keywords are not supported as it can't be done by Tarantool client

**NOTE** GreaterThan and other comparison keywords are not supported yet.