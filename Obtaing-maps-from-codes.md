Using SP (`wdId`=[Q174](https://www.wikidata.org/wiki/Q174) at [`br-state-codes`](https://github.com/datasets-br/state-codes/blob/master/data/br-state-codes.csv)) as example. There are 3 ways to obtain a map from state code or `wdId`:

## Link to the OSM map
When starting from WdId , you can directly use Wikidata JSON,  [Wikidata dump JSON](https://raw.githubusercontent.com/datasets-br/state-codes/master/data/dump_wikidata/SP.json), the OSM relation ID is the claim `P402`, and its value must be used with `https://www.openstreetmap.org/relation/{value}` that is [298204](https://www.openstreetmap.org/relation/298204) in this case.

## Locator map image
At the [Wikidata dump JSON](https://raw.githubusercontent.com/datasets-br/state-codes/master/data/dump_wikidata/SP.json), the locator image is the claim `P242`, and its value must be used with the URL `https://commons.wikimedia.org/wiki/File:`. In this case you obtain the [Wiki.commons file-descriptor of SP](https://commons.wikimedia.org/wiki/File:Brazil_Sao_Paulo_Sao_Paulo_location_map.svg), so can to obtain the thumb-image:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9c/Brazil_Sao_Paulo_Sao_Paulo_location_map.svg/200px-Brazil_Sao_Paulo_Sao_Paulo_location_map.svg.png)

## Dumped GEOJSON

See  `/data/dump_osm` folder and the 2-letter code, in this case SP, so [`data/dump_osm/SP.geojson`](https://github.com/datasets-br/state-codes/blob/master/data/dump_osm/SP.geojson).

