### hedgesnear

```sh
/cs hedgesnear <radius> [options]
```

Traces all hedges around the player

Default options:
```json
{
  "block": "leaves:4",
  "height": 2,
  "offset": 1,
  "onGround": true,
  "ignoreBuildings": true,
  "ignoreVegetation": true,
  "ignoredBlocks": ["see below"],
  "allowedBlocks": ["see below"]
}
```

Examples :

```sh
/cs hedgesnear 7
/cs hedgesnear 50 {"block":"stone","height":3}
```

![](images/hedges-.png)