Denotes what the caller of the service should do with the resulting data. Since multiple actions are supported the results should be encapsulated in a list.

```json
[ {
    "action": "addNetworks|updateNetwork|addTables|updateTables|updateLayouts|updateSelection",
    "data" : <response data for action>
  }
]
```

 - <a name="addNetworks"></a>`addNetworks`: Add the given networks to the current workspace. The result should be a list of CX2 networks. [Example](addNetworks-Example)
     
 - <a name="updateNetwork"></a>`updateNetwork`: Update the current network in the workspace. The `result` attribute should be a single CX2 network. [Example](updateNetwork-Example)
    
    

 - <a name="addTables"></a>`addTables`: **TO BE ADDED IN FUTURE** Add new tables to the workspace. The `result` attribute should be a JSON object. [Example](addTables-Example)

   ```json
   {
      "id": string, // Table name, e.g., "enrichment"
      "columns": [{ "id": attribute_name, "type": attribute_datatype }],
      "rows": { "node_id": node_record }
   }
   ```


 - <a name="updateTables"></a>`updateTables`: Update existing tables in the workspace. The `result` attribute should be a list of JSON objects. [Example](updateTables-Example)

    ```json
    [
      {
        "id": string, // Table name, e.g., "nodes", "edges", "enrichment"
        "columns": [{ "id": attribute_name, "type": attribute_datatype, "default": optional_default_value }],
        "rows": { "row_id": table_record } // `row_id` should be `node_id` for node table and `edge_id` for edge table
      }
    ]
    ```

    Example:

    ```json
     {
       "id": "nodes",
       "columns": [{"id": "count", "type": "integer", "notes": "string" }],
       "rows": {
                  "1": { "count": 10, "notes": "lowerest"}
                  "2": { "count": 24} 
                  }
     }
    ```
  
    When Cytoscape Web receives this result, it will add or update attribute **count** and **notes** on nodes 1 and 2 with values specified in "rows". 1 and 2 are the cxid of the node.


 - <a name="updateLayouts"></a>`updateLayouts`: Update the layouts of the networks in the workspace. The `result` attribute should be a JSON list. [Example](updateLayouts-Example)

   ```json
    [
      {
        "id": number,
        "x": number,
        "y": number,
        "z": number // Optional
      }
    ]
   ```

- <a name="updateSelection"></a>`updateSelection`: Update the selection states of nodes and edges. The `result` attribute should be a JSON object. [Example](updateSelection-Example)

    ```json
    {
      "nodes": [number], // Node IDs
      "edges": [number]  // Edge IDs
    }
    ```