Denotes what the caller of the service should do with the resulting data. Since multiple actions are supported the results should be encapsulated in a list.

 - <a name="addNetworks"></a>`addNetworks`: Add the given networks to the current workspace. The `result` attribute in the response body from the server-side task should be a list of CX2 networks.

    ```json
    [
      {
        "action": "addNetworks",
        "data":  [ CX2Network object1, CX2Network object2 ]
      }
    ]
    ```

    Example:

    ```json
    [ 
       { 
         "action": "addNetworks",
         "data": [[{"CXVersion": "2.0", "hasFragments": false}, {"metaData": [{"elementCount": 1, "name": "attributeDeclarations"}, 
                   {"elementCount": 1, "name": "networkAttributes"}, {"elementCount": 2, "name": "nodes"}, 
                   {"elementCount": 1, "name": "edges"}]}, 
                   {"attributeDeclarations": [{"networkAttributes": {"name": {"d": "string"}}, "nodes": {"name": {"d": "string"}, 
                   "age": {"d": "integer"}}, "edges": {"weight": {"d": "double"}}}]}, {"networkAttributes": [{"name": "network name"}]}, 
                   {"nodes": [{"id": 0, "v": {"name": "node 1", "age": 5}}, {"id": 1, "v": {"name": "node 2", "age": 10}}]}, 
                   {"edges": [{"id": 0, "s": 0, "t": 1, "v": {"weight": 0.3}}]}, {"status": [{"error": "", "success": true}]}]]
       }
    ]
    ```
     
 - <a name="updateNetwork"></a>`updateNetwork`: Update the current network in the workspace. The `result` attribute should be a single CX2 network. [Click here for example](updateNetwork-Example)

   ```json
    [
      {
        "action": "addNetworks",
        "data":  CX2Network
      }
    ]
    ```
    
    

 - <a name="addTables"></a>`addTables`: **TO BE ADDED IN FUTURE** Add new tables to the workspace. The `result` attribute should be a JSON object:

   ```json
   {
      "id": string, // Table name, e.g., "enrichment"
      "columns": [{ "id": attribute_name, "type": attribute_datatype }],
      "rows": { "node_id": node_record }
   }
   ```


 - <a name="updateTables"></a>`updateTables`: Update existing tables in the workspace. The `result` attribute should be a list of JSON objects:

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


 - <a name="updateLayouts"></a>`updateLayouts`: Update the layouts of the networks in the workspace. The `result` attribute should be a JSON list:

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

- <a name="updateSelection"></a>`updateSelection`: Update the selection states of nodes and edges. The `result` attribute should be a JSON object:

    ```json
    {
      "nodes": [number], // Node IDs
      "edges": [number]  // Edge IDs
    }
    ```