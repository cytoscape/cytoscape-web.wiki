
September 30, 2024

Version 1

# Motivation

This specification outlines the necessary interface for implementing and registering a Service-App within Cytoscape Web. It enables users to integrate new functions, such as new layout methods, into the Cytoscape ecosystem and activate these services in Cytoscape Web.

# Disclaimer

This Service-App Framework is still a work in progress and may change. This documentation may contain errors and omissions. You have been warned 

# Design Overview

Workflow diagram of a service-based app. Green bordered boxes are client-side functions in Cytoscape Web.

![Cytoscape Web Application Overall Design](images/cyWebServiceAppSpec2.png)

[Download the PowerPoint file](images/CyWebAppSpec.pptx)

When Cytoscape Web sends a task request to the backend service, the request body should have [this data structure](Task-Request)

The result of a request should have [this data structure](Task-Result-Response)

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

A service-based app may have any number of endpoints. To register with Cytoscape Web, it must implement the endpoints outlined in this spec. Each endpoint must include the specified data field in its response, with additional attributes permissible but ignored by Cytoscape Web.

An [Open API yaml file](files/service-app.yaml) that could be fed to [openapi-generator](https://github.com/OpenAPITools/openapi-generator) to create a REST service

1. **Metadata**: Provides service name, description, parameters, and validation methods.

   |          |                                                         |
   |----------|---------------------------------------------------------|
   | **Method**      | GET                                                     |
   | **Path**        | `/`                                                     |
   | **Return Code** | Success: 200 (OK)<br/>Error: 400 (Bad Request) or 500 (Internal Server Error)  |

   **Response Data Structure:**

   ```json
   {
     "serviceInputDefinition": Object (SelectionMethod),
     "cyWebActions": [string],
     "cyWebMenuItem": Object (RootMenu),
     "name": string,
     "description": string,
     "showDescriptionInDialog": boolean,
     "author": string,
     "citation": string,
     "version": string,
     "parameters": [
       Object (Parameter)
     ]
   }
   ```

   See [Service Metadata](Service-Metadata) for more information.

2. **Service Status**: Indicates service running status.

   |          |                                                         |
   |----------|---------------------------------------------------------|
   | **Method**      | GET                                                     |
   | **Path**        | `/status`                                               |
   | **Return Code** | Success: 200 (OK)<br/>Error: 503 (Service Unavailable) or 500 (Internal Server Error) |

   **Response:**

   ```json
   {
     "status": "ok",
     "version": "1.0.0",
     "numberOfRunningTasks": 6
   }
   ```

3. **Task Request**: For client task request, there are two modes one using `Content-Type: application/json` and one using `Content-Type: multipart/form-data` 

   **Task Request using** `Content-Type: application/json`:

   |                  |                                                 |
   |------------------|-------------------------------------------------|
   | **Method**       | POST                                            |
   | **Path**         | `/`                                             |
   | **Request Header** | `Content-Type: application/json`               |
   | **Return Code**  | Success: 202 (Accepted)<br/>Error: 400 (Bad Request) or 500 (Internal Server Error) |

   **Request Body:**

   ```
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

   ```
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
   | **Return Code**  | Success: 200 (OK)<br/>Error: 404 (Not Found) or 500 (Internal Server Error) |

   **Response:**

   ```json
   {
      "progress": number // 0 - 100 where 100 means complete
      "message": string // information about progress of processing or description if failed
      "status": string // One of the following: submitted, processing, complete, failed
      "result": null
   }
   ```

   See [Task Result Response](Task-Result-Response) for more information, just note **result** will be set to ``null`` for this endpoint

5. **Task Result**: Provides status and result of a specific task.

   |          |                                                 |
   |----------|-------------------------------------------------|
   | **Method**       | GET                                            |
   | **Path**         | `/<taskID>`                                    |
   | **Return Code**  | Success: 200 (OK)<br/>Error: 404 (Not Found) or 500 (Internal Server Error) |

   **Response:**

   ```json
   {
      "id": string,
      "status": string,
      "message": string,
      "progress": number,
      "result": object
   }
   ```

   See [Task Result Response](Task-Result-Response) for more information.

6. **Task Deletion**: Deletes the specified task. If a task is still running when a delete request is received, the server should stop the task and delete it.

   |          |                                                 |
   |----------|-------------------------------------------------|
   | **Method**       | DELETE                                         |
   | **Path**         | `/<taskID>`                                    |
   | **Return Code**  | Success: 204 (No Content)<br/>Error: 404 (Not Found) or 500 (Internal Server Error) |

---

**Prototype service up at:** https://cd.ndexbio.org/cy/cytocontainer/v1/updatetablesexample

---

