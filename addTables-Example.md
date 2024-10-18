Format of response for [addTables results](result#action).

**TO BE IMPLEMENTED IN THE FUTURE**

```json
[
  { 
    "action": "addTables",
    "data": {
             "id": string, // Table name, e.g., "enrichment"
             "columns": [{ "id": attribute_name, "type": attribute_datatype }],
             "rows": { "node_id": node_record }
            }
  }
]
```

