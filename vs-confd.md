**Confd** (https://github.com/kelseyhightower/confd) is a great configuration management tool from Kelsey Hightower. 

Main focuses are:
* keeping **local configuration files** up-to-date using data stored in etcd, consul, dynamodb, redis, zookeeper or env vars and processing template resources.
* reloading applications to pick up new config file changes

### When to choose Configo
* Your app doesn't use file-based configuration, but **environment variables**
* You want to use [[encryption]]
* You use [Vault](./Vault-source)
* You're searching for something [simple to integrate](./#Usage)

### When to choose Confd
* You have to store configuration in files
* Watching and reloading of a configuration is a must for you