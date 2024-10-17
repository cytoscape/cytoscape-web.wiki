Format of response for [updateTables cyWebAction](cyWebAction#updateTables)

```json
[
  {
    "action": "updateTables",
    "data": [
             {
               "id": string, // Table name, e.g., "nodes", "edges", "enrichment"
               "columns": [{ "id": attribute_name, "type": attribute_datatype, "default": optional_default_value }],
               "rows": { "row_id": table_record } // `row_id` should be `node_id` for node table and `edge_id` for edge table
             }
            ]
  }
]
```

Example:

```json
[
  {
    "action": "updateTables",
    "data": [
              {
                "id": "nodes", 
                "columns": [{"id": "count", "type": "integer", "notes": "string" }],
                "rows": {
                          "1": { "count": 10, "notes": "lowerest"}
                          "2": { "count": 24} 
                        }
              }
            ]
  }
]
```
