# Sample Queries

## List `logevents`

```json
GET _search 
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
}
```

## List `logevents` in date range

```json
GET _search 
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
}
```