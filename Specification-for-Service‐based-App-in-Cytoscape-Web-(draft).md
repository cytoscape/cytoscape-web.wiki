Jan 18, 2024

# Motivation

This specification outlines the necessary interface for implementing and registering a service-based app within Cytoscape Web. It enables users to integrate new functions, such as new layout methods, into the Cytoscape ecosystem and activate these services in Cytoscape Web.

# Design Overview 
Work flow diagram of a service based app. Green bordered boxes are client side functions in Cytoscape Web.

![Cytoscape Web Application Overall Design](images/CyWebAppSpec.png)

When Cytoscape Web sends a task request to the backend service, the request body should have this data structure:

```
 {
   "algorithm": string,
   "data": object,
   "parameters": object
 }
``` 

**Flields**

 - **algorithm**: name of the algorithm, based on user's selection in UI.
 - **data**: an object created using the instruction defined in the "selectedData" attribute in the app definition.
 - **parameters**: an object that stores the user input data from the UI. Its structure is derived from the service metadata declaration.

The result of a request should have this data structure:

```
{
  "id": string,
  "status": string,
  "message": string,
  "progress": number,
  "result": object
}
```

**Fields**

 - **id**: task identifier.
 - **status**: the current status of the specified task. Its value should be one of this:
    - `submitted`
    - `processing`
    - `complete`
    - `failed`
  - **message**: holds the error message when task is failed.
  - **progress**: a floating number between 0 and 100 denoting the progress of the task in percentage. 
  - **result**: result of the request. Its format varies depend on the action attribute defined in the app definition.  

## Client Side

On the client side, Cytoscape Web utilizes an **apps** attribute to determine the apps to be loaded.For service-based apps, entries in this object are used to generate new menu items linked to registered services.

The configuration object is located in: 

1. The configuration file of Cytoscape Web.
2. The user's account profile.
3. The workspace profile.

Configurations lower in this list override those higher up.  

The value of **apps** is a list of **AppDefinition** objects, each AppDefinition object has the following structure:

```
  {
    "type": string,
    "url": string,
    "selectedData": Object (SelectionMethod)
    "action": string,
    "rootMenu": string
  }
```

The Definition of the fields are:

 - **type**: The app's type (remote service-based or client app). Its value can be one of these strings
     - `service`
     - `client`
 - **url**: The app's URL (Service location or path to the client app bundle). For example: `"https://cd.ndexbio.org/cd/communitydetection/v1"`
 - **selectedData**: (Optional) Data type that the app processes as input of the service(Service apps only). This attribute describes how to assemble the **data** attribute in the request body when creating a task on the backend service. It should have this JSON structure:

    ```
      {
        "type": string,
        "scope": string,
        "parameters": object
      }
    ``` 
    Fields:
    
    - **type**: Denoting the source of the data. valid values are:
      - ``nodes`` The app uses the node table as input data.
      - ``edges`` The app uses the edge table as input data.
      - ``network`` The app processes the entire network (current network) as input data.
    - **scope**: One of these values: 
      - ``dynamic`` (default) If there selected elements use selected elements. Otherwise use all elements.
      - ``selected`` Only send the selected elements to the service. If there is no selection, menu item for this app will be gried out.
      -  ``all`` Always send all elements to the service.

    - **parameters**: Additional parameters for each source type. 

      For ``nodes`` and ``edges``, they are:
        - **columns**: list of columns that need to be created. Each element in this list is an object like this:
           ```
             {
               "name": string
               "description": string,
               "dataType": string, 
               "allowMultipleSelection": boolean
               "columnName": string 
             }
           ```
          Cytoscape Web will create a dropdown list of the possible columns for users to pick from. The meaning of each attribute is:
             - **name**: the label text of the dropdown list. It will also be used as the column name in the generated data block.
             - **description**: A short description of the column. Will be used as the hint in the UI.
             - **dataType**: data type of the attribute. When it is defined, Cytoscape Web will use it to filter the dropdown list. If this field is omitted, the dropdown will contain all columns. 
             - **allowMultipleSelection**: default to **false**, which means only one column can be picked for each parameter. When set to **true**, all selected columns in the dropdown will be used to serialize the data. 
             - **columnName**: name of the column that should automatically included. No UI control will be generated for this column. It will be treated like a preselected value for **name** attribute. Value of this attribute can be a list if **allowMultipleSelection** is set to true.

          Based on the declaration in the parameters attribute, node or edge table will be serialized to a json object in this format and used as the value of "data" attribute in the request:
  
        ```
         {
           id: "nodes|edges",
           columns: [{id: attribute_name, type: attribute_datatype}],
           rows: {node_id: node_record }
         }
        ```
     
      For network, they are
        - **model**: One of these values:
           - ``network``: full cx2 network
           - ``graph``: graph in cx2 format ( ids only)
        - **format**: one of these value:
           - ``cx2``
           - ``edge list``. The format of edge list. (not sure this should be a list or tsv) Each element is a tab delimited string which has this format:
 
             `source_id target_id edge_id interaction`

 - **action**: (Optional) The action that the app reacts to the return values (Service apps only). Supported values are:
   - ``AddNetworks``: Add the given networks to the current workspace. The "result" attribute in the response body from the server side task should be a list of cx2 networks.
     
   - ``UpdateNetwork``: Update the current network in the current workspace. The "result" attribute in the response body from the server side task should be a single cx2 networks.
   - ``AddTables``: Add new tables to the current workspace. The "result" attribute in the response body from the server side task should be a 
JSON object with this structure:
     ```
       {
           "id": string,   // table name, for example, "enrichment", ...
           columns: [{id: attribute_name, type: attribute_datatype}],
           rows: {node_id: node_record }
       }
     ``` 
   - ``UpdateTables``: Update the existing tables in the current workspace. The "result" attribute in the response body from the server side task should be a list of JSON object with this structure:
     ```
      [ 
       {
           "id": string,   // table name, for example, "nodes","edges","enrichment", ...
           columns: [{id: attribute_name, type: attribute_datatype}],
           rows: {row_id: table_record }.  // row_id should be node_id for node table and edge_id for edge_table
       } 
      ] 
     ``` 
   - ``UpdateLayouts``: Update the layouts of the networks in the current workspace. The "result" attribute in the response body from the server side task should be a JSON list with structure:
     ```
     [ 
       {
          "id": number,
          "x": number,
          "y": number,
          "z": number // optional  
       }
      ]
     ```
   - ``UpdateSelection``: Update the selection states of nodes and edges. The "result" attribute in the response body from the server side task should be a JSON list with structure:
     ```
      {
        "nodes":  [ number ] // node ids
        "edges":  [ number ] // edge ids
      }
     ```
 - ``rootMenu``: (Optional) The name of the root menu item to which the app is registered under. Default is under the App menu.


**Reference interface**: 
https://github.com/cytoscape/cytoscape-web/blob/app-menu/src/components/ToolBar/AppMenu/AppDefinition.ts


## Service Side

A service may have any number of endpoints. To register with the Cytoscape Web, it must implement the endpoints outlined in this spec. Each endpoint must include the specified data field in its response, with additional attributes permissible but ignored by Cytoscape Web. 

1. **Metadata**. Provides service name, description, parameters and validation methods.

   | &nbsp; | &nbsp; |
   |--------|--------|
   | Method | GET |    
   | Path | `/` |
   | Return code |  Success: 200 (OK) <br> Error: 400(Bad Request) or 500 (Internal server Error)  |

    Response Data structure: <br>

    ```
       NOTE: Work in progress
       {
         "selectedData": Object (SelectionMethod)
         "action": string,
         "rootMenu": string
         "name": string,
         "description": string,
         "version": string,
         "parameters": [
            Object (Parameter)
         ]
       }
    ```
  
    Response: Data structure of **Parameter** that is stored under ``parameters`` in a list above: <br>
 
    ``` 
       {
          "displayName": "Algorithm",  // key of the parameter, used to display as the label
          "description": "Choose to use Louvain or newer Leiden algorithm",   // used as tooltip or hint.
          "type": "value", // textBox. Other values can be "dropDown", "radio", "checkBox", "nodeColumn" or "edgeColumn". checkBox is only for boolean values in this spec. 
          "valueList": ["value1", "value2".. ]   // only applicable when type=dropDown. It will be used to populate the dropDown.  
          "defaultValue": "louvain",  //Default value for textBox. Or selected value for dropDown, or checked value for checkBox.
          "validationType": "string", //Can be used for filter of "nodeColumn" or "edgeColumn" listed.
          "validationHelp": "Must be set to louvain or leiden",
          "validationRegex": "louvain|leiden",    // will be ignored for dropdown, checkbox, nodeColumn and edgeColumn.
          "minValue": null,   //only applies to numeric values textBox
          "maxValue": null.   //only applies to numeric values textBox 
      }
    ```


2. **Service status**. Indicates service running status. 

   | &nbsp; | &nbsp; |
   |--------|--------|
   | Method | GET |
   | Path | `/status` |
   | Return code | Success: 200 (OK) <br> Error: 503(Service Unavailable) or 500 (Internal Server Error) |

    Response: A JSON object which includes "status" (ok/error) and "version", plus optional runtime information.

    ```
    {
        "status": "ok",
        "version": "1.0.0",
        "numberOfRunningTasks": 6,
    }
    ```

3. **Task submission**. For client request submission

    | &nbsp; | &nbsp; |
    |--------|--------|
    | Method | POST |
    | Path | `/` |
    | Request Header | content-type: application/json |
    | Return code | Success: 202 (Accepted) <br> Error:400 (Bad Request) or 500 (Internal Server Error) |

    Request Body: 
     ```
    {
      "algorithm": "louvain", // name of the algorithm
      "parameters": { "additionalProp1": "string", "additionalProp2": "string"}   // additional parameters for the algorithm
      "data":  cx2,    // data object constructed according to the selectedData attribute.
    }
    ```

    Response: A JSON object with "id" attribute for task ID. For example:
 
    ```
    {
      "id": "261fb9b7-75af-4f1a-9caa-e57a4b5fc349"
    }
    ```

4. **Task status**. returns status of a specific task.

    | &nbsp; | &nbsp; |
    |--------|--------|
    | Method | GET |
    | Path | / `<taskID>/status` |
    | Return code | Success: 200 (OK) <br> Error: 404(Not Found) or 500 (Internal Server Error) |

    Response:
	Need to have a progress attribute in the status object.

5. **Task result**.  Provides status and result of a specific task.

    | &nbsp; | &nbsp; |
    |--------|--------|
    | Method | GET |
    | Path   | `/<taskID>` |
    | Return code | Success: 200 (OK) <br>Error: 404(Not Found) or 500 (Internal Server Error) |

    Response:

6. **Task deletion**. Delete the specified task

    | &nbsp; | &nbsp; |
    |--------|--------|
    | Method | DELETE |
    | Path  | `/<taskID>` |
    | Return code: | Success: 204 (No Content) <br> Error: 404(Not Found) or 500 (Internal Server Error) |



Prototype service up at: http://cd.ndexbio.org/cd/ 
