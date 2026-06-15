# Задание 1. Elasticsearch

Установите и запустите Elasticsearch, после чего поменяйте параметр cluster_name на случайный.

Приведите скриншот команды 'curl -X GET 'localhost:9200/_cluster/health?pretty', сделанной на сервере с установленным Elasticsearch. Где будет виден нестандартный cluster_name.

## Решение 

Поднимаем elasticsearch в docker

```
docker run -d \
  --name elasticsearch \
  -p 9200:9200 \
  -e "discovery.type=single-node" \
  -e "cluster.name=ilyas-cluster-42" \
  -e "xpack.security.enabled=false" \
  elasticsearch:8.13.0
```

![screenshots](screenshots/elasticsearch.png)

# Задание 2. Kibana

Установите и запустите Kibana.

Приведите скриншот интерфейса Kibana на странице http://<ip вашего сервера>:5601/app/dev_tools#/console, где будет выполнен запрос GET /_cluster/health?pretty.

## Решение

Создаем сеть
```
docker network create elastic
```

Подключаем контейнер созданый в задании 1 к сети
```
docker network connect elastic elasticsearch
```

Запускаем kibana
```
docker run -d \
  --name kibana \
  --network elastic \
  -p 5601:5601 \
  -e "ELASTICSEARCH_HOSTS=http://elasticsearch:9200" \
  kibana:8.13.0
```
![screenshots](screenshots/kibana.png)

# Задание 3. Logstash

Установите и запустите Logstash и Nginx. С помощью Logstash отправьте access-лог Nginx в Elasticsearch.

Приведите скриншот интерфейса Kibana, на котором видны логи Nginx.

## Решение 

Поднимаем контейнер с Nginx в docker
```
docker run -d \
  --name nginx \
  --network elastic \
  -p 8081:80 \
  --log-driver gelf \
  --log-opt gelf-address=udp://localhost:12201 \
  nginx:latest
```

создаем отдельный каталог в корне проекта, в нем размещаем [nginx.conf](logstash/nginx.conf)

Запускаем logstash с монтированием лога nginx и конфига
```
docker run -d \
  --name logstash \
  --network elastic \
  -p 12201:12201/udp \
  -v ~/projects/elk/logstash/nginx.conf:/usr/share/logstash/pipeline/nginx.conf \
  logstash:8.13.0 \
  logstash -f /usr/share/logstash/pipeline/nginx.conf
```
![screenshots](screenshots/logstash.png)

# Задание 4. Filebeat.

Установите и запустите Filebeat. Переключите поставку логов Nginx с Logstash на Filebeat.

Приведите скриншот интерфейса Kibana, на котором видны логи Nginx, которые были отправлены через Filebeat.

## Решение 

создаем отдельный каталог в корне проекта, в нем размещаем [filebeat.yml](filebeat/filebeat.yml)

меняем имя владельца на root 
```
sudo chown root:root ~/projects/elk/filebeat/filebeat.yml
```

запускаем Filebeat
```
docker run -d \
  --name filebeat \
  --network elastic \
  --user root \
  -v ~/projects/elk/filebeat/filebeat.yml:/usr/share/filebeat/filebeat.yml:ro \
  -v /var/lib/docker/containers:/var/lib/docker/containers:ro \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  docker.elastic.co/beats/filebeat:8.13.0
  ```

  ![screenshots](screenshots/filebeat.png)