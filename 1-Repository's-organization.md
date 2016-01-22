This project has the following folder list:

## Files ##

This folder has tools used to run the import and cross check application. However they are not necessary if you download the latest release of the application and in addition if the geographic cross check in regard to coordinates in water is already processed. These files exist for visualization of the tools used to develop the application. Some files with their descriptions are:

* SourceCountries.7z: List of all countries registered in the temporary country table, sourced from UN data.
* land_coast_R.7z: Raster file used to generate the database segregating water, land and coastal areas
* Map.png: A picture of the raster file
* querys.txt: A list of queries used to create all tables necessary for the application
* README.txt: A short description of metadata of the raster file
* waterbody.7z: Compressed land_coast database so that the application can search information
* origin_stat_inventory.7z: Compressed inventory database that can search the origin status (native, non-native) of taxa 

## OccurrencesValidation ##

This folder contains all source code of the import and cross check application. It is developed with [JDK 8 and Netbeans](http://www.oracle.com/technetwork/articles/javase/jdk-netbeans-jsp-142931.html)

## Libs ##

This folder contains the packages necessary for developing the upload and cross check application. These files are included in the release:

* [json_simple-1.1.jar](https://code.google.com/p/json-simple/)
* [mysql-connector-java-5.1.20-bin.jar](http://www.mysql.com/products/connector/)
* [RCaller.jar](https://github.com/jbytecode/rcaller)
* [sqlite-jdbc-3.8.7.jar](https://bitbucket.org/xerial/sqlite-jdbc)

## Wiki ##

This folder contains some files necessary for the wiki

## RScripts ##

This folder contains some scripts in R to help in the vertical process of uploading and downloading data from datasource