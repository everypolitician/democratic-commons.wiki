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
    * **<electoral_district>** (electoral districts for the admin areas)
      * _<electoral_district>.dbf, <electoral_district>.cpg, <electoral_district>.prj, <electoral_district>.shp, <electoral_district>.shx_
        * The shapefile containing polygons of the type of electoral district listed. 
      * _<electoral_district>.csv_
        * The attributes of the shapefile as a csv. Should be the same as `ogr2ogr -f csv  <electoral_district>.csv <electoral_district>.shp`
      * _<electoral_district>-COPYRIGHT_
        * Licence and conditions of use.
    * _index.json_
      * JSON describing the contents of the subfolders in `boundaries/build/`
  * **scripts**
    * _some_script.py_
      scripts to download or process source data.
  * **source**
    * _sources.shp_
      Unmodified source files.
    * _source.txt_
      Information about where the source files come from
* **legislative**
* **executive**



