Spring Cloud Config (http://cloud.spring.io/spring-cloud-config/) provides server and client-side support for externalized configuration for Spring Boot apps in a distributed system.

### When to choose Configo
* You don't want to host Spring Cloud Config Server
* You want to configure JAVA_OPTS, logging options, JVM startup properties, etc...
* You already have (or want to have) configuration in sources like [Redis](./Redis-source), [Vault](./Vault-source), [HTTP](./URL-source), [Consul](./Consul-source), [DynamoDB](./DynamoDB-source), [Etcd](./Etcd-source), [etc...](./)
* Your app is not based on Spring Boot

### When to choose Spring Cloud Config
* You don't have an access to modify how your jar is being executed (like `java -jar app.jar`)
* Environment variables doesn't suit your configuration needs