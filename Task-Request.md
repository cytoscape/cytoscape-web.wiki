When caller sends a request to the backend service, the request body should have this data structure:

```json
{
  "data": object,
  "parameters": Object (Parameter)
}
```

**Fields:**

 * **data**: An object created using the instruction defined in the [serviceInputDefinition](https://github.com/cytoscape/cytoscape-web/wiki/serviceInputDefinition) attribute in the service metadata.

 * **parameters**: An object that stores the user input data from the UI. Its structure is derived from the service metadata declaration.