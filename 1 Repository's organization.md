This project has the next folder list:

## Cross Check Files ##

This folder was created for save all history of the files uploaded for the process of Cross Check. Into this folder have others folders with the name of the file to import to the database. 

Generally every folder saves the log's of every event done. Every child folder has the next structure

* 1-Import (Folder): In this folder are saved the [logs](https://github.com/teamcwrciat/occurrencesvalidation/wiki/3-Log) of the process of import. Every file starts with a number which is used for to version by  every attempt of import to the database, later we need add "-" for separated of the [log](https://github.com/teamcwrciat/occurrencesvalidation/wiki/3-Log) name

* 2-Validation (Folder): This folder contains the logs of every step that were executed in the cross check process. The name of the logs file have the next syntax: starts with the step's name (for example step1, step2, etc.), later by "-", the next is a number that represent the version, continued by other "-" and finished the log type

* 3-RunQuery (Folder): This folder save the logs with errors about of update into database. The name of logs start with a number for the version, continued by "-" and finished with type log

* Source (File): Is the source file processed. Every "Source" file have the same name that the folder

## Files ##

This folder has tools for run the application, however they are not necessary if you download de last release of application and the water database already processed. Those files are for that people can see the tools used in the develop of application. Some files with their description are:

* Countries.xlsx: List of all countries register in the temporal table for country.
* land_coast_R.7z: Raster file source from was generate the database for water, land and coast.
* Map.png: It is a picture of the raster file
* querys.txt: It is list of queries for create all table neccesary for the application
* README.txt: It has a short description about metadata of the raster file
* waterbody.7z: Compressed database for the application can search information

## ImporterTables ##

This folder contains all source code of application. It is develop with [JDK 8 and Netbeans](http://www.oracle.com/technetwork/articles/javase/jdk-netbeans-jsp-142931.html)

## Libs ##

In this folder we can find the packages neccesary for develop application. Those files are included in the release. The files are:

* [json_simple-1.1.jar](https://code.google.com/p/json-simple/)
* [mysql-connector-java-5.1.20-bin.jar](http://www.mysql.com/products/connector/)
* [RCaller-2.4-SNAPSHOT.jar](https://code.google.com/p/rcaller/)
* [sqlite-jdbc-3.8.7.jar](https://bitbucket.org/xerial/sqlite-jdbc)

## Wiki ##

This folder contains some files neccesary for the wiki