The result returned by this service is an ordered list of objects that denote an action with **action** attribute along and result stored under **data** attribute. 

The list allows for multiple actions to be returned.

For details on the format of values in `data` field, click the **Example** link next to each action below.

```json
[ 
   {
      "action": "addNetworks|updateNetwork|addTables|updateTables|updateLayouts|updateSelection|openURL",
      "data" : <response data for action>
   }
]
```

## action

 Must correspond to entry in [cyWebActions](cyWebActions) list and denotes what to perform. Information about these actions and examples can 
 be found here:

 - <a name="addNetworks"></a>`addNetworks`: Add the given networks to the current workspace. [Example](addNetworks-Example)
     
 - <a name="updateNetwork"></a>`updateNetwork`: Update the current network in the workspace. [Example](updateNetwork-Example)

 - <a name="addTables"></a>`addTables`: **TO BE ADDED IN FUTURE** Add new tables to the workspace. [Example](addTables-Example)

 - <a name="updateTables"></a>`updateTables`: Update existing tables in the workspace. [Example](updateTables-Example)

 - <a name="updateLayouts"></a>`updateLayouts`: Update the layouts of the current network in the workspace. [Example](updateLayouts-Example)

 - <a name="updateSelection"></a>`updateSelection`: Update the current network selection states of nodes and edges. [Example](updateSelection-Example)
 
 - <a name="openURL"></a>`openURL`: Open URL in a new tab in the browser [Example](openURL-Example)

## data

 The data to return with each action. 

 - ``addNetworks`` and ``updateNetwork``: Is a list of [CX2 networks](https://cytoscape.org/cx/cx2/specification/cytoscape-exchange-format-specification-(version-2)/) or a single [CX2 network](https://cytoscape.org/cx/cx2/specification/cytoscape-exchange-format-specification-(version-2)/) respectively
 - ``updateTables`` and ``addTables``: Is a JSON of this format:
  
   ```json
   {
       "id": string, // Table name, e.g., "node", "edge", "enrichment"
       "columns": [{ "id": attribute_name, "type": attribute_datatype, "default": optional_default_value }],
       "rows": { "row_id": table_record } // `row_id` should be `node_id` for node table and `edge_id` for edge table
   }
   ```

 - ``updateLayouts``: Is a JSON of this format:
  
   ```json
   todo
   ```

 - ``updateSelection``: Is a JSON of this format:
  
   ```json
   todo
   ```

 - ``openURL``: 

 See [action](#action) section above for examples