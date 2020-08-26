### gis

```sh
/cs gis_fr [options]
/cs gis_jp [options]
```

![](images/ign.png)

Get better elevation data in France & Japan

Default options:
```json
{
  "smooth": true,
  "ignoreWater": false,
  "ignoredBlocks": ["see below"],
}
```

Examples:

```sh
/cs gis_fr
/cs gis_jp {"smooth":false,"ignoreWater":true}
```

![](images/ign-.png)