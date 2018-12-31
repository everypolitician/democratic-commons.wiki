### Key
* **directory**
  * explanation
  * _file_
    * explanation

### Repository Structure Layout
* **boundaries**
  * **build**
    * **country**
      * _country.dbf, country.cpg, country.prj, country.shp, country.shx etc_
        * The shapefile of the country outline.
      * _county.csv_
         * A csv of the country.shp attributes. _Should_ be the output of `ogr2ogr -f csv country.csv country.shp`  
    * **<some_admin_area>**
    * **<some_electoral districts>**
    * _index.json_
      * JSON describing the contents of the subfolders in `boundaries/build/`
  * **scripts**
  * **source**
 
* **legislative**
* **executive**



