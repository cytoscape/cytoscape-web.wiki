**inputNetwork** attribute is under [serviceInputDefinition](serviceInputDefinition) and denotes that a full network should be sent to the service. 


```json
   "inputNetwork" : {
       "model" : string,
       "format" : string
   }
```

**NOTE:** This attribute is only examined if [type](serviceInputDefinition#type) is set to `network`. 

## Fields

### model

 One of these values:

 * `network`: Full CX2 network. [Example CX2Network](Example-CX2Network)
 * `graph`: Graph in CX2 format (IDs only). [Example CX2Network IDs only](Example-CX2Network-IDs-only)

### format

 One of these values:

 * `cx2`: Network in CX2 format.
 * `edgelist`: The format of the edge list. [Example Edgelist](Example-Edgelist) -- **NOT IMPLEMENTED YET**



    