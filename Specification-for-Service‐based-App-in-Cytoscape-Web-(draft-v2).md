
September 30, 2024

# Motivation

This specification outlines the necessary interface for implementing and registering a service-based app within Cytoscape Web. It enables users to integrate new functions, such as new layout methods, into the Cytoscape ecosystem and activate these services in Cytoscape Web.

# Design Overview

Workflow diagram of a service-based app. Green bordered boxes are client-side functions in Cytoscape Web.

![Cytoscape Web Application Overall Design](images/cyWebServiceAppSpec2.png)

[Download the PowerPoint file](images/CyWebAppSpec.pptx)

When Cytoscape Web sends a task request to the backend service, the request body should have this data structure:

```json
{
  "data": object,
  "parameters": Object (Parameter)
}
```

**Fields**

- **data**: An object created using the instruction defined in the "selectedData" attribute in the app definition.
- **parameters**: An object that stores the user input data from the UI. Its structure is derived from the service metadata declaration.

The result of a request should have this data structure:

```json
{
  "id": string,
  "status": string,
  "message": string,
  "progress": number,
  "result": object
}
```

**Fields**

- **id**: Task identifier.
- **status**: The current status of the specified task. Its value should be one of these:
  - `submitted`
  - `processing`
  - `complete`
  - `failed`
- **message**: Holds the error message when the task has failed.
- **progress**: A floating number between 0 and 100 denoting the progress of the task in percentage.
- **result**: Result of the request. Its format varies depending on the action attribute defined in the app definition.

## Client Side

On the client side, Cytoscape Web utilizes an **apps** attribute to determine the service-based apps to be loaded. Entries in this object are used to generate new menu items linked to registered services.

The configuration object is located in:

1. The configuration file of Cytoscape Web.
2. The user's account profile.
3. The workspace profile.

Configurations lower in this list override those higher up.

The value of **apps** is a list of **AppDefinition** objects. Each `AppDefinition` object has the following structure:

```json
{
  "url": string
}
```

**Fields:**

- **url**: The app's URL (service location or path to the client app bundle). For example: `"https://cd.ndexbio.org/cy/updatetablesexample"` with a swagger page showing usage at https://cd.ndexbio.org/cy/

**Reference Interface:**  
[AppDefinition.ts](https://github.com/cytoscape/cytoscape-web/blob/app-menu/src/components/ToolBar/AppMenu/AppDefinition.ts)

## Service Side

A service may have any number of endpoints. To register with Cytoscape Web, it must implement the endpoints outlined in this spec. Each endpoint must include the specified data field in its response, with additional attributes permissible but ignored by Cytoscape Web.

1. **Metadata**: Provides service name, description, parameters, and validation methods.

   |          |                                                         |
   |----------|---------------------------------------------------------|
   | **Method**      | GET                                                     |
   | **Path**        | `/`                                                     |
   | **Return Code** | Success: 200 (OK)  
                      Error: 400 (Bad Request) or 500 (Internal Server Error)  |

   **Response Data Structure:**

   ```json
   {
     "serviceInputDefinition": Object (SelectionMethod),
     "cyWebAction": string,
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

   - **serviceInputDefinition**: Defines the input of the service (Service apps only). This attribute describes how to assemble the `data` attribute in the request body when creating a task on the backend service. It should have this JSON structure:

     ```json
     {
       "type": string,
       "scope": string,
       "inputColumns": object,
       "inputNetwork": object
     }
     ```

     **Fields:**

     - **type**: Denoting the source of the data. Valid values are:
       - `nodes`: The app uses the node table as input data.
       - `edges`: The app uses the edge table as input data.
       - `network`: The app processes the entire network (current network) as input data.

     - **scope**: One of these values and it only applies to the current network:
       - `dynamic` *(default)*: If there are selected elements, use selected elements. Otherwise, use all elements.
       - `selected`: Only send the selected elements to the service. If there is no selection, the menu item for this app will be grayed out.
       - `all`: Always send all elements to the service. 


     - **inputColumns**: List of columns that need to be created. For `nodes` and `edges` only. Each element in this list is an object like this:

         ```json
         {
           "name": string,
           "description": string,
           "dataType": string,
           "allowMultipleSelection": boolean,
           "defaultColumnName": string,
           "columnName": string
         }
         ```

         **Fields:**

         - **name**: The label text of the dropdown list. It will also be used as the column name in the generated data block.
         - **description**: A short description of the column. Used as a hint in the UI.
         - **dataType**: Data type of the attribute. When defined, Cytoscape Web uses it to filter the dropdown list. If omitted, the dropdown will contain all columns.
         - **allowMultipleSelection**: Defaults to `false`, meaning only one column can be picked for each parameter. When set to `true`, all selected columns in the dropdown will be used to serialize the data.
         - **defaultColumnName**: (Optional) The default selection in the column name dropdown. If the column specified in field doesn't exist in node or edge table, no selection will be make. 
         - **columnName**: Name of the column that should be automatically included. No UI control will be generated for this column. Treated like a preselected value for **name** attribute. If this column doesn't exist in the network, when a use run the app, Cytoscape Web will give an error tell this column is missing from the network. When **columnName** is defined, **name**, **description**, **dataType** and **defaultColumnName** will be ignored by Cytoscape Web.

         Based on the declaration in the `inputColumns` attribute, the node or edge table will be serialized to a JSON object in this format and used as the value of the `data` attribute in the request:

         ```json
           {
             "columns": [{ "id": attribute_name, "type": attribute_datatype }],
             "rows": { "node_id": node_record }
           }
         ```
         Example columns and node_record
          ```json
           {
             "columns": [{"id": "col1", "type": "integer" }],
             "rows": {
                       "1": { "col1": 10}
                     }
           }
          ```

     - **inputNetwork**: For `network` type only.

       ```json
        "inputNetwork" : {
          "model" : string,
          "format" : string
        }
       ```

       **Fields:**

       - **model**: One of these values:
           - `network`: Full CX2 network.
           - `graph`: Graph in CX2 format (IDs only).

       - **format**: One of these values:
           - `cx2`
           - `edgelist`: The format of the edge list. Each element is a tab-delimited string in the format:

           ```
           source_id    target_id    edge_id    interaction
           ```

   - **cyWebAction**: The action that the app reacts to the return values (Service apps only). Supported values are:

     - <a name="addNetworks"></a>`addNetworks`: Add the given networks to the current workspace. The `result` attribute in the response body from the server-side task should be a list of CX2 networks.

       ```json
       [ CX2Network object1, CX2Network object2 ]
       ```

       Example:

       ```json
       [[{"CXVersion": "2.0", "hasFragments": false}, {"metaData": [{"elementCount": 1, "name": "attributeDeclarations"}, 
        {"elementCount": 1, "name": "networkAttributes"}, {"elementCount": 2, "name": "nodes"}, {"elementCount": 1, "name": "edges"}]}, 
        {"attributeDeclarations": [{"networkAttributes": {"name": {"d": "string"}}, "nodes": {"name": {"d": "string"}, 
         "age": {"d": "integer"}}, "edges": {"weight": {"d": "double"}}}]}, {"networkAttributes": [{"name": "network name"}]}, 
        {"nodes": [{"id": 0, "v": {"name": "node 1", "age": 5}}, {"id": 1, "v": {"name": "node 2", "age": 10}}]}, 
        {"edges": [{"id": 0, "s": 0, "t": 1, "v": {"weight": 0.3}}]}, {"status": [{"error": "", "success": true}]}]]
       ```
     - `updateNetwork`: Update the current network in the workspace. The `result` attribute should be a single CX2 network.

     - `addTables`: **TO BE ADDED IN FUTURE** Add new tables to the workspace. The `result` attribute should be a JSON object:

       ```json
       {
         "id": string, // Table name, e.g., "enrichment"
         "columns": [{ "id": attribute_name, "type": attribute_datatype }],
         "rows": { "node_id": node_record }
       }
       ```

     - `updateTables`: Update existing tables in the workspace. The `result` attribute should be a list of JSON objects:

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
      
       When Cytoscape Web receive this result, it will add or update attribute **count** and **notes** on nodes 1 and 2 with values specified in "rows". 1 and 2 are the cxid of the node.


     - `updateLayouts`: Update the layouts of the networks in the workspace. The `result` attribute should be a JSON list:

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

     - `updateSelection`: Update the selection states of nodes and edges. The `result` attribute should be a JSON object:

       ```json
       {
         "nodes": [number], // Node IDs
         "edges": [number]  // Edge IDs
       }
       ```

   - **cyWebMenuItem**: An object that specifies how to create the menu item for this service. It has these attributes:

     ```json
       "cyWebMenuItem": {
           "root": string,
            "path": [ { Object (MenuItemPath) } ]
        }
       ``` 
       The above example will put add a submenu "Example" under "Apps" menu if it doesn't exist, and then a menu item "Service" under "Example" submenu. 

     **Fields**

      - **root** Defines what root menu this service is under. Supported values are `Layout` | `Analysis` | `Tools` | `Apps`. When this value is missing, the menu item will be added under the `Apps` menu.
      - **path** A list of **MenuItemPaths** that specifies the hierarchy of submenu and menu item for this service. Each object in the list has these attributes:
        
        ```json
        { 
          "name": string,
          "gravity": int
        }
        ```
         - **name**: Display name of the submenu or menu item. 
         - **gravity**: The relative position of the menu item. Lower number means higher in the menu.

    - **Parameters**: List of Parameter objects that denote parameters to display to the user:
   
      ```json
      {
         "displayName": "Algorithm", // Key of the parameter, used as the label
         "description": "Choose to use Louvain or newer Leiden algorithm", // Tooltip or hint
         "type": "text", // Other values: "dropDown", "radio", "checkBox", "nodeColumn", "edgeColumn"
         "valueList": ["louvain", "leiden"], // Applicable when type="dropDown"
         "defaultValue": "louvain", // Default or selected value
         "validationType": "string|number|digits", // Data type is only used for text field or data type. It is ignored for other input types.
        "columnTypeFilter": "number|list|<cx2 type>", //Only for node or edge column type.
                                     //Can be one of the cx2 supported datatype, number(for long or integer) or list(for any list type)                       
        "validationHelp": "Must be set to louvain or leiden",
        "validationRegex": "louvain|leiden", // Ignored for certain types
        "minValue": null, // Applies to numeric textBox
        "maxValue": null  // Applies to numeric textBox
      }
      ```

      **Fields**

      * **displayName**:
      * **description**:
      * **type**:
      * **valueList**:
      * **defaultValue**:

    
      * **validationType**:
 
         * ``number`` Allow only floating point numbers or numbers with decimals (24.5, 12, -1234.23433). Can be limited by maxValue and minValue

         * ``digits`` Allow only digits that are wholenumbers ie (1,2,3,34,-1,-10). A (-) at the start is allowed to denote negative numbers. Can be limited by maxValue and minValue

         * ``string`` Allow ASCI characters. Can be limited by validationRegex

         ```json
         {
           "displayName": "Configuration Model",
           "description": "Configuration model which must be one of following:: RB, RBER, CPM, Suprise, Significance, Default",
           "type": "text",
           "valueList": null,
           "defaultValue": "Default",
           "validationType": "string",
           "columnTypeFilter": null,
           "validationHelp": "Must be one of following: RB, RBER, CPM, Suprise, Significance, Default",
           "validationRegex": "RB|RBER|CPM|Suprise|Significance|Default",
           "minValue": null,
           "maxValue": null
         }
         ```

      * **columnTypeFilter**:
      * **validationHelp**:
      * **validationRegex**:
      * **minValue**:
      * **maxValue**:


2. **Service Status**: Indicates service running status.

   |          |                                                         |
   |----------|---------------------------------------------------------|
   | **Method**      | GET                                                     |
   | **Path**        | `/status`                                               |
   | **Return Code** | Success: 200 (OK)  
                      Error: 503 (Service Unavailable) or 500 (Internal Server Error) |

   **Response:**

   ```json
   {
     "status": "ok",
     "version": "1.0.0",
     "numberOfRunningTasks": 6
   }
   ```

3. **Task Submission**: For client request submission.

   |                  |                                                 |
   |------------------|-------------------------------------------------|
   | **Method**       | POST                                            |
   | **Path**         | `/`                                             |
   | **Request Header** | `Content-Type: application/json`               |
   | **Return Code**  | Success: 202 (Accepted)  
                       Error: 400 (Bad Request) or 500 (Internal Server Error) |

   **Request Body:**

   ```json
   {
     "parameters": { "<Parameter display Name>": "value1", "param2": "value2" }, // Additional parameters
     "data": "cx2" // Data object constructed according to the selectedData attribute
   }
   ```

   **NOTE:** For flag only parameters such as ``checkBox`` just set value of parameter to empty string ``""``

   Example:

   ```json
     "parameters" : { "Configuration Model": "RBER", }
   ```

   **Response:**

   ```json
   {
     "id": "261fb9b7-75af-4f1a-9caa-e57a4b5fc349"
   }
   ```

4. **Task Status**: Returns status of a specific task.

   |          |                                                 |
   |----------|-------------------------------------------------|
   | **Method**       | GET                                            |
   | **Path**         | `/<taskID>/status`                             |
   | **Return Code**  | Success: 200 (OK)  
                       Error: 404 (Not Found) or 500 (Internal Server Error) |

   **Response:** Should include a `progress` attribute in the status object.

5. **Task Result**: Provides status and result of a specific task.

   |          |                                                 |
   |----------|-------------------------------------------------|
   | **Method**       | GET                                            |
   | **Path**         | `/<taskID>`                                    |
   | **Return Code**  | Success: 200 (OK)  
                       Error: 404 (Not Found) or 500 (Internal Server Error) |

   **Response:** Depends on the task's action and result.

6. **Task Deletion**: Deletes the specified task. If a task is still running when a delete request is received, the server should stop the task and delete it.

   |          |                                                 |
   |----------|-------------------------------------------------|
   | **Method**       | DELETE                                         |
   | **Path**         | `/<taskID>`                                    |
   | **Return Code**  | Success: 204 (No Content)  
                       Error: 404 (Not Found) or 500 (Internal Server Error) |

---

**Prototype service up at:** [http://cd.ndexbio.org/cy/](http://cd.ndexbio.org/cy/) 

---

