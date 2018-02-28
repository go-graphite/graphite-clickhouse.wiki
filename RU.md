## Параметры соединения с ClickHouse

В адрес `clickhouse.url` можно вписать любые параметры соединения, логин и пароль пользователя:
```
[clickhouse]
url = "http://graphite:qwerty@localhost:8123/?max_query_size=2097152&readonly=2&log_queries=1"
```
Наиболее полезные параметры:
* [readonly](https://clickhouse.yandex/docs/ru/single/#readonly)=2 - Просто на всякий случай
* [max_query_size](https://clickhouse.yandex/docs/ru/single/#max_query_size)=2097152
* [max_ast_elements](https://clickhouse.yandex/docs/ru/single/#max_ast_elements)=1000000
* [max_execution_time](https://clickhouse.yandex/docs/ru/single/#max_execution_time)=60
* [max_rows_to_read](https://clickhouse.yandex/docs/ru/single/#max_rows_to_read)=200000000 - Полезно чтобы избежать выполнения ну очень больших запросов (на большое количество метрик и длительный промежуток времени)