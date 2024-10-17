Service Metadata has this structure and is returned by **GET** endpoint of [Get Meta Data endpoint](Specification-for-Service‐based-App-in-Cytoscape-Web-(draft-v2)#service-side)

```json
   {
     "serviceInputDefinition": Object (SelectionMethod),
     "cyWebActions": [string],
     "cyWebMenuItem": Object (RootMenu),
     "name": string,
     "description": string,
     "author": string,
     "citation": string,
     "version": string,
     "parameters": [
       Object (Parameter)
     ]
   }
   ```

**Fields:**

 - [serviceInputDefinition](serviceInputDefinition): Defines the input of the service (Service apps only). This attribute describes how to 
   assemble the `data` attribute in the request body when creating a task on the backend service.

 - [cyWebActions](cyWebActions): The ordered list of actions that the caller should perform with the returned data.
   Actions can be following values: `addNetworks|updateNetwork|addTables|updateTables|updateLayouts|updateSelection`

 - [cyWebMenuItem](cyWebMenuItem): An object that specifies how to create the menu item for this service. 

 - ``name``

 - ``description``

 - ``author``

 - ``citation``

 - ``version``

 - [parameters](parameters): List of Parameter objects that denote parameters to display to the user