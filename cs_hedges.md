### hedges

```sh
/cs hedges [options]
```

Traces all hedges in an area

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
/cs hedges
/cs hedges {"block":"stone","height":3}
```

![](images/hedges-.png)
