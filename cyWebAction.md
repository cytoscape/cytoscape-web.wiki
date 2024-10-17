Denotes what the caller of the service should do with the resulting data. Since multiple actions are supported the results should be encapsulated in a list.

```json
[ {
    "action": "addNetworks|updateNetwork|addTables|updateTables|updateLayouts|updateSelection",
    "data" : <response data for action>
  }
]
```

 - <a name="addNetworks"></a>`addNetworks`: Add the given networks to the current workspace. [Example](addNetworks-Example)
     
 - <a name="updateNetwork"></a>`updateNetwork`: Update the current network in the workspace. [Example](updateNetwork-Example)
    
    

 - <a name="addTables"></a>`addTables`: **TO BE ADDED IN FUTURE** Add new tables to the workspace. [Example](addTables-Example)

 - <a name="updateTables"></a>`updateTables`: Update existing tables in the workspace. [Example](updateTables-Example)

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