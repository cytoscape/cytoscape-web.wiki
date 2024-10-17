Format of response for [addTables cyWebAction](cyWebAction#addTables)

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
```json

