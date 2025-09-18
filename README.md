# Common Kafka Commands

### 1. Execute command inside docker container using terminal 
```bash
> docker-compose exec ${container-name} ${command}
```
#### **Example.**
```bash
> docker-compose exec kafka-mark-one /opt/bitnami/kafka/bin/kafka-topic.sh --list --bootstrap-server host.docker.internal:9092
```

