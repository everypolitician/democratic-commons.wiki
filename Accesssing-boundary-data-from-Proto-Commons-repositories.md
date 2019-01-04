# Getting Boundary Data
## If you have git installed:
  * Run `git clone git@github.com:everypolitician/proto-commons-<country-name>.git` with the name of your country substituted for '<country-name>'

## If you don't have git installed:
  * Click on 'Clone or Download' and select 'Download as zip'
  * If you only want a subdirectory there are several solutions listed [here](https://stackoverflow.com/questions/7106012/download-a-single-folder-or-directory-from-a-github-repo) but the simplest is probably [DownGit](https://minhaskamal.github.io/DownGit/#/home)

# Using Boundary Data

## Schema
There are three fields common to all the boundary files

|Field|Description|
|-----|-----------|
|MS_FB|'[OCD Division ID](https://github.com/opencivicdata/ocd-division-ids) like identifier'|
|MS_FB_PARE|OCD parent id|
|WIKIDATA|The Wikidata QID|  

There will also be a at least an English name field, and probably a local language name field. However the naming of these fields is not consistent. However it is recorded in `boundaries/build/index.json`

Any other fields will be derived from the source files. Refer to source.txt for where these files were obtained and any known schema information.

## Format
Boundary data is currently supplied as a Shapefile, while this isnt necessarily ideal, it is the enduring lingua franca of GIS. If you want the data in another format it should be easy to use QGIS to export the features to another format. Alternatively if you're comfortable at the commandline you can use the excellent ogr2ogr tool. E.g.:
* `ogr2ogr -f GeoJSON output.geojson input.shp`

## Licence
Licencing information is available in the `*-COPYRIGHT` file in each boundary directory.
