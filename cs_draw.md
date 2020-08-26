### draw

```sh
/cs draw <file> [block] [options]
```
Traces any imported shape of an OpenStreetMap query - railroads, roads, etc.

Default options:
```json
{
  "block": "gold_block",
  "height": 1,
  "offset": 0,
  "onGround": true,
  "ignoreBuildings": true,
  "ignoreVegetation": true,
  "ignoredBlocks": ["see below"],
  "allowedBlocks": ["see below"]
}
```

Setup :
 - Create a `drawings` folder inside `/config/worldedit`.
 - Get a geoJSON/KML file of valid tracings / OR
 - Choose one of the following links:
   - [Rails - bounding box](http://overpass-turbo.eu/s/TwW) (Select the desired region using the map)
   - [Rails - name](http://overpass-turbo.eu/s/TwY) (Replace with a specific railroad name) [(find a railroad name)](#%f0%9f%94%8d-find-a-railroad-name)
 - Click `Run` > `Export` > `download/copy as GeoJSON`
 - Place the file in the `drawings` folder.

Examples :

```sh
/cs draw rails1 iron_block
/cs draw file3 stone {"height":5,"onGround":false}
```
