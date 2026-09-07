# ELK: лог-пайплайн Nginx → Logstash/Filebeat → Elasticsearch → Kibana

Сбор и визуализация логов Nginx: два варианта доставки логов в Elasticsearch —
через Logstash (GELF) и через Filebeat (чтение Docker-логов напрямую) — с
разбором отладки на каждом шаге.

## Архитектура

```
nginx (gelf driver) --udp:12201--> logstash --> elasticsearch <--> kibana
nginx (docker logs)  <---------- filebeat  -->
```

Все сервисы подняты как Docker-контейнеры в общей сети `elastic`.

## Стек

- Elasticsearch 8.13.0 — хранилище и поиск по логам
- Kibana 8.13.0 — визуализация
- Logstash 8.13.0 — приём логов по GELF/UDP, парсинг, отправка в Elasticsearch
- Filebeat 8.13.0 — альтернативный сборщик логов, читает их прямо из Docker

## Elasticsearch

```bash
docker run -d \
  --name elasticsearch \
  -p 9200:9200 \
  -e "discovery.type=single-node" \
  -e "cluster.name=ilyas-cluster-42" \
  -e "xpack.security.enabled=false" \
  elasticsearch:8.13.0
```

Проверка: `curl -X GET 'localhost:9200/_cluster/health?pretty'`

![Elasticsearch запущен, кластер здоров](screenshots/elasticsearch.png)

## Kibana

```bash
docker network create elastic
docker network connect elastic elasticsearch

docker run -d \
  --name kibana \
  --network elastic \
  -p 5601:5601 \
  -e "ELASTICSEARCH_HOSTS=http://elasticsearch:9200" \
  kibana:8.13.0
```

![Kibana Dev Tools, health-запрос к Elasticsearch](screenshots/kibana.png)

## Доставка логов через Logstash

Nginx отправляет access-логи по GELF/UDP на Logstash, который парсит их по
конфигу [`logstash/nginx.conf`](logstash/nginx.conf) и пишет в Elasticsearch.

```bash
docker run -d \
  --name nginx \
  --network elastic \
  -p 8081:80 \
  --log-driver gelf \
  --log-opt gelf-address=udp://localhost:12201 \
  nginx:latest

docker run -d \
  --name logstash \
  --network elastic \
  -p 12201:12201/udp \
  -v ~/projects/elk/logstash/nginx.conf:/usr/share/logstash/pipeline/nginx.conf \
  logstash:8.13.0 \
  logstash -f /usr/share/logstash/pipeline/nginx.conf
```

**Отладка:** дефолтный pipeline Logstash конфликтовал с кастомным —
логи не доходили до Elasticsearch, пока не запустил контейнер с явным указанием
своего pipeline-файла (`-f nginx.conf`) вместо дефолтного `pipelines.yml`.
Также порт 12201/udp изначально не был проброшен наружу контейнера — GELF-пакеты
от Nginx никуда не долетали, пока не добавил `-p 12201:12201/udp`.

![Логи Nginx в Kibana через Logstash](screenshots/logstash.png)

## Доставка логов через Filebeat

Переключил поставку логов с Logstash на Filebeat — он читает Docker-логи
Nginx напрямую через сокет и файлы контейнера, минуя промежуточный парсинг.

```bash
sudo chown root:root ~/projects/elk/filebeat/filebeat.yml

docker run -d \
  --name filebeat \
  --network elastic \
  --user root \
  -v ~/projects/elk/filebeat/filebeat.yml:/usr/share/filebeat/filebeat.yml:ro \
  -v /var/lib/docker/containers:/var/lib/docker/containers:ro \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  docker.elastic.co/beats/filebeat:8.13.0
```

**Отладка:** Filebeat отказывался стартовать, пока конфиг `filebeat.yml`
имел групповые/прочие права на запись — Beats требует, чтобы владельцем
файла конфигурации был root и права были ужесточены (`chown root:root`,
никаких `go-w`), иначе он считает файл небезопасным и не запускается.

![Логи Nginx в Kibana через Filebeat](screenshots/filebeat.png)


