[<- HOME](https://github.com/aman0302/cheatsheet/wiki)
# KAFKA

## PRE-REQUISITES

> `zookeeper`

## INSTALLATION

#### MACOS
```shell
brew install kafka
```

#### MANAGE SERVER
```shell
brew services <start|stop|restart> kafka
```

## OPERATIONS

#### VIEW TOPIC 
```shell
/usr/local/bin/kafka-topics --zookeeper localhost:2181 --list

```
#### CREATE TOPIC
```shell
/usr/local/bin/kafka-topics --zookeeper localhost:2181 --create --replication-factor 1 --partitions 1 --topic <topic_name>

```
#### DELETE TOPIC
```shell
/usr/local/bin/kafka-topics --delete --zookeeper localhost:2181 --topic <topic_name>
```

## CONFIGURATIONS


> `server.properties` LOCATION  `/usr/local/etc/kafka/server.properties`
> ```
> delete.topic.enable=true
> ```

