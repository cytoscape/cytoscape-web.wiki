Format of response for [openURL results](result#action)

```json
[
  {
    "action": "openURL",
    "data": {
              "url": string // URL to open
              "target": null //omit or set to null, in future this will set name of iframe within Cytoscape Web
            }
  }
]
```

`target` should always be set to `null`. In future this will set name of iframe within Cytoscape Web

Example:

```json
[
  {
    "action": "openURL",
    "data": {
              "url": "https://www.cytoscape.org",
              "target": null
            }
  }
]
```