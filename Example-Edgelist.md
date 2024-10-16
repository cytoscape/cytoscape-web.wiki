# Example Edgelist

This page provides an example of the `edgelist` **format** that can be set in [inputNetwork](Service-Based-App-Attribute-inputNetwork) attribute.

The edge list format is a tab-delimited string in the format:

```
source_id    target_id    edge_id    interaction
```

**Example**

```
source_id    target_id    edge_id    interaction
0            1            0          interacts-with
1            2            1          binds
```