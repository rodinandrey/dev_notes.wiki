Агрегация в общем виде на примере товаров магазина
```
{
"aggs": {
    "category": {
      "terms": {
        "field": "category"
      }
    }
  }
}
```
в ответе видим

```
"aggregations": {
        "category": {
            "doc_count_error_upper_bound": 0,
            "sum_other_doc_count": 45,
            "buckets": [
                {
                    "key": 3,
                    "doc_count": 10195
                },
                {
                    "key": 4,
                    "doc_count": 154
                },
                ...
            ]
        }
    }
```