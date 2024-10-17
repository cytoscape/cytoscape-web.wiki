Denotes the ordered list of actions caller of the service should do with the resulting data. In the future multiple actions will be supported, hence the list of actions. 

For details on the format of values in `data` field, click the **Example** link next to each action below.

```json
[ 
  {
    "action": "addNetworks|updateNetwork|addTables|updateTables|updateLayouts|updateSelection",
    "data" : <response data for action>
  }
]
```

 - <a name="addNetworks"></a>`addNetworks`: Add the given networks to the current workspace. [Example](addNetworks-Example)
     
 - <a name="updateNetwork"></a>`updateNetwork`: Update the current network in the workspace. [Example](updateNetwork-Example)

 - <a name="addTables"></a>`addTables`: **TO BE ADDED IN FUTURE** Add new tables to the workspace. [Example](addTables-Example)

 - <a name="updateTables"></a>`updateTables`: Update existing tables in the workspace. [Example](updateTables-Example)

 - <a name="updateLayouts"></a>`updateLayouts`: Update the layouts of the current network in the workspace. [Example](updateLayouts-Example)

 - <a name="updateSelection"></a>`updateSelection`: Update the current network selection states of nodes and edges. [Example](updateSelection-Example)