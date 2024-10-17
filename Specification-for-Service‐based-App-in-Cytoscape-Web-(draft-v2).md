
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

- **data**: An object created using the instruction defined in the "serviceInputDefinition" attribute in the service metadata.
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

   - [serviceInputDefinition](serviceInputDefinition): Defines the input of the service (Service apps only). This attribute describes how to assemble the `data` attribute in the request body when creating a task on the backend service.

   - [cyWebActions](cyWebActions): The ordered list of actions that the caller should perform with the returned data.
     Actions can be following values: `addNetworks|updateNetwork|addTables|updateTables|updateLayouts|updateSelection`

   - [cyWebMenuItem](cyWebMenuItem): An object that specifies how to create the menu item for this service. 

   - ``name``

   - ``description``

   - ``author``

   - ``citation``

   - ``version``

   - [parameters](parameters): List of Parameter objects that denote parameters to display to the user:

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
     "parameters": { 
                     "<Parameter display Name>": "value1", 
                     "param2": "value2" // Additional parameters
                   }, 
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

   **Response:**

   ```json
   {
      "progress": number // 0 - 100 where 100 means complete
      "status": string // One of the following: submitted, processing, complete, failed
      "result": null
   }
   ```

   Will be a [Task Result Response](Task-Result-Response) with **result** set to ``null``

5. **Task Result**: Provides status and result of a specific task.

   |          |                                                 |
   |----------|-------------------------------------------------|
   | **Method**       | GET                                            |
   | **Path**         | `/<taskID>`                                    |
   | **Return Code**  | Success: 200 (OK)  
                       Error: 404 (Not Found) or 500 (Internal Server Error) |

   **Response:**

   ```json
   {
      "progress": number // 0 - 100 where 100 means complete
      "status": string // One of the following: submitted, processing, complete, failed
      "result": object (result)
   }
   ```

   See [Task Result Response](Task-Result-Response) for format of result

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

