# Sample Queries

## List `logevents`

```
curl -XGET "http://localhost:9200/_search" -H 'Content-Type: application/json' -d'
{
  "query": {
    "bool": {
      "must": [
        {"term": {
          "_type": {
            "value": "logevent"
          }
        }
        }
      ]
    }
  }
}'
```

## List `logevents` in date range

```bash
curl -XGET "http://localhost:9200/_search" -H 'Content-Type: application/json' -d'
{
  "_source": {
    "includes": ["pid","dateLogged" ]
  }, 
  "query": {
    "bool": {
      "must": [
        {
          "term": {
            "_type": {
              "value": "logevent"
            }
          }
        },
        {
          "term": {
            "event": {
              "value": "read"
            }
          }
        },
        {
          "range": {
            "dateLogged": {
              "gte": "2018-02-01T00:00:00Z",
              "lt": "2018-03-01T00:00:00Z"
            }
          }
        }
      ]
    }
  }
}'
```