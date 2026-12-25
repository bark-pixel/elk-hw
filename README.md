# Домашнее задание к занятию "ELK" - Баркаев Андрей

Для выполнения заданий использовал MacBook Air M1 и Docker Compose.
Версия Elasticsearch, Kibana, Logstash и Filebeat: 7.17.13.

## Задание 1. Elasticsearch

Установил и запустил Elasticsearch в Docker.
Изменил имя кластера на `bark-elk-a7f3`.

Проверил состояние кластера командой:

```bash
curl -X GET 'localhost:9200/_cluster/health?pretty'
```

Кластер работает, статус green.

![Elasticsearch](screenshots/01-elasticsearch.webp)

## Задание 2. Kibana

Добавил Kibana в Docker Compose и подключил к Elasticsearch.

Открыл Kibana по адресу http://localhost:5601.

В Dev Tools выполнил запрос:

```http
GET /_cluster/health?pretty
```

Получил ответ 200 OK.

![Kibana](screenshots/02-kibana.webp)

## Задание 3. Logstash

Запустил Nginx и Logstash.
Настроил запись access-логов Nginx в файл и передачу
этих логов через Logstash в Elasticsearch.

Для проверки отправил 20 HTTP-запросов:

```bash
for i in {1..20}; do
  curl -s -o /dev/null -w "%{http_code}\n" \
    "http://localhost:8080/?source=logstash&request=$i"
done
```

В Kibana создал шаблон индекса `nginx-logstash-*`.
В разделе Discover отображаются все 20 записей.

![Logstash](screenshots/03-logstash.webp)

## Задание 4. Filebeat

Остановил Logstash:

```bash
docker compose stop logstash
```

Настроил Filebeat для чтения access-лога Nginx
и отправки записей напрямую в Elasticsearch.

Запустил Filebeat:

```bash
docker compose -f docker-compose.yml \
  -f docker-compose.filebeat.yml up -d filebeat
```

Отправил 30 новых HTTP-запросов:

```bash
for i in {1..30}; do
  curl -s -o /dev/null -w "%{http_code}\n" \
    "http://localhost:8080/?source=filebeat&request=$i"
done
```

Создал в Kibana шаблон индекса `nginx-filebeat-*`.
Все 30 записей отображаются в Discover.

![Filebeat](screenshots/04-filebeat.webp)

Проверил количество документов в Elasticsearch:

| Индекс | Количество документов |
| --- | ---: |
| nginx-logstash-2026.12.25 | 20 |
| nginx-filebeat-2026.12.25 | 30 |

Количество записей в индексе Logstash не изменилось.
Новые логи поступают через Filebeat.

## Конфигурационные файлы

- [Docker Compose](docker-compose.yml)
- [Docker Compose для Filebeat](docker-compose.filebeat.yml)
- [Конфигурация Nginx](nginx/default.conf)
- [Конфигурация Logstash](logstash/logstash.conf)
- [Конфигурация Filebeat](filebeat/filebeat.yml)
