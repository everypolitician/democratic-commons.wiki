### Key
* **directory**
  * explanation
  * _file_
    * explanation

### Repository Structure Layout
* **boundaries**
  * **build**
    * **<admin_area>** (admin areas are generally the country, flacs, and local government areas)
      * _<admin_area>.dbf, <admin_area>.cpg, <admin_area>.prj, <admin_area>.shp, <admin_area>.shx_
        * The shapefile containing polygons of the type of admin area listed. 
      * _<admin_area>.csv_
        * The attributes of the shapefile as a csv. Should be the same as `ogr2ogr -f csv  <admin_area>.csv <admin_area>.shp`
      * _<admin_area>-COPYRIGHT_
        * Licence and conditions of use.
    * **<some_electoral districts>**
    * _index.json_
      * JSON describing the contents of the subfolders in `boundaries/build/`
  * **scripts**
  * **source**
 
* **legislative**
* **executive**



