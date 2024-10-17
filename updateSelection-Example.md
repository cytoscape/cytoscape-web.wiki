Format of response for [updateSelection cyWebAction](cyWebAction#updateSelection)

```json
[
  {
    "action": "updateSelection",
    "data": {
              "nodes": [number], // Node IDs
              "edges": [number]  // Edge IDs
            }
  }
]
```

Example:

```json
[
  {
    "action": "updateSelection",
    "data": {
              "nodes": [0, 15, 25],
              "edges": [3, 6]
            }
  }
]
```