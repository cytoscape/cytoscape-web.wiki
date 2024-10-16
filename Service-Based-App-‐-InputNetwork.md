# InputNetwork

This attribute is part of the Metadata returned by a a serivce based app service and denotes what data should be sent to the service. In this case the service is requesting a full network with all attributes or just the nodes and edges and no attributes.

```json
   "inputNetwork" : {
       "model" : string,
       "format" : string
   }
```

## Fields

### model

 One of these values:

 * `network`: Full CX2 network. [Example CX2Network](Example-CX2Network)
 * `graph`: Graph in CX2 format (IDs only). [Example CX2Network IDs only](Example-CX2Network-IDs-only)

### format

 One of these values:

 * `cx2`: Network in CX2 format.
 * `edgelist`: The format of the edge list. [Example Edgelist](Example-Edgelist)



    