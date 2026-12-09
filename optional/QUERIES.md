# Optional R3: queries

Index: `bytown-events`. Elasticsearch listens on `localhost:9200`.

## Count the events with status 500 or more

```bash
curl -X GET "http://localhost:9200/bytown-events/_count" -H 'Content-Type: application/json' -d '{"query":{"range":{"status":{"gte":500}}}}'
```

Golden signal: Errors — this query counts events with HTTP status codes of 500 or higher.

## Count the events for each status code

```bash
curl -X GET "http://localhost:9200/bytown-events/_search" -H 'Content-Type: application/json' -d '{"size":0,"aggs":{"events_by_status":{"terms":{"field":"status"}}}}'
```
