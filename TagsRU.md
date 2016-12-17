# Теги
## Принцип работы
Для поиска по тегам используется отдельная таблица в ClickHouse:

```sql
CREATE TABLE graphite_tag (
    Date Date,
    Level UInt32,
    Tag1 String, 
    Path String, 
    Tags Array(String),
    Version UInt32
) ENGINE = ReplacingMergeTree(Date, (Tag1, Level, Path), 8192, Version);
```

Каждая метрика присутствует в таблице столько раз, сколько тегов к ней привязано (с каждым из тегов в качестве `Tag1`)
