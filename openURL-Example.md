Format of response for [openURL results](result#action)

```json
[
  {
    "action": "openURL",
    "data": {
              "url": string // URL to open

            }
  }
]
```


Example:

```json
[
  {
    "action": "openURL",
    "data": {
              "url": "https://www.cytoscape.org"
            }
  }
]
```