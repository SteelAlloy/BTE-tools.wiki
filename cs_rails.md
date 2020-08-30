### rails

```sh
/cs rails [options]
```

Traces all railroads in an area

Default options:

```json
{
  "block": "iron_block",
  "offset": 0,
  "height": 1,
  "regex": "^.*$",
  "onGround": true,
  "ignoreBuildings": true,
  "ignoreVegetation": true,
  "ignoredBlocks": ["see below"],
  "allowedBlocks": ["see below"]
}
```

Examples :

```sh
/cs rails
/cs rails {"regex":"(subway|tram)"}
```

![](images/rails-.png)