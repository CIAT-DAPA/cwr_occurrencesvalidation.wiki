This project has the following folder list:

## Cross Check Files ##

This folder was created to save all history of the files uploaded for the cross check process. In this folder is found folders named following the data upload filenames. 

Generally every folder saves the logs of every event performed. Every child folder has the following structure:

* 1-Import (Folder): In this folder is saved the [logs](https://github.com/teamcwrciat/occurrencesvalidation/wiki/3-Log) of the import process. Every file starts with a number which is used to track each attempt to import the data to the database. Later we need add "-" in order to separate the [log](https://github.com/teamcwrciat/occurrencesvalidation/wiki/3-Log) name

* 2-Validation (Folder): This folder contains the logs of every step that were executed in the cross check process. The names of the logs files have the following syntax: starts with the step's name (for example step1, step2, etc.), then by "-", then a number that represents the version, continued by other "-" and finishing with the log type (e.g. ok, error, etc.)

* 3-RunQuery (Folder): This folder saves the error logs regarding the database update process during the cross check process. The name of logs start with a number for the version, continued by "-" and finishing with the log type

* Source (File): Is the source file processed. Every "Source" file has the same name as its folder

## Files ##

This folder has tools used to run the import and cross check application. However they are not necessary if you download the last release of the application and in addition if the geographic cross check in regard to coordinates in water is already processed. These files exists for visualization of the tools used to develop the application. Some files with their descriptions are:

* Countries.xlsx: List of all countries registered in the temporal table for country, sourced from UN data.
* land_coast_R.7z: Raster file used to generate the database segregating water, land and coastal areas
* Map.png: A picture of the raster file
* querys.txt: A list of queries used to create all tables necessary for the application
* README.txt: A short description of metadata of the raster file
* waterbody.7z: Compressed land_coast database so that the application can search information

## ImporterTables ##

This folder contains all source code of the import and cross check application. It is developed with [JDK 8 and Netbeans](http://www.oracle.com/technetwork/articles/javase/jdk-netbeans-jsp-142931.html)

## Libs ##

In this folder we can find the packages necessary for developing the upload and cross check application. These files are included in the release:

* [json_simple-1.1.jar](https://code.google.com/p/json-simple/)
* [mysql-connector-java-5.1.20-bin.jar](http://www.mysql.com/products/connector/)
* [RCaller-2.4-SNAPSHOT.jar](https://code.google.com/p/rcaller/)
* [sqlite-jdbc-3.8.7.jar](https://bitbucket.org/xerial/sqlite-jdbc)

## Wiki ##

This folder contains some files necessary for the wiki