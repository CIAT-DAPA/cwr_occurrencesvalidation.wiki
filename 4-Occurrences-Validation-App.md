The application and the libs can be download from the [last release](https://github.com/teamcwrciat/occurrencesvalidation/releases), however the following is important to note:

* The occurrences, countries and metadata are saved into a database of [My Sql](http://dev.mysql.com/downloads/mysql/) 
    * The Scripts for the tables are in the folder called Files
* Review the [configuration file](https://github.com/CIAT-DAPA/cwr_occurrencesvalidation/wiki/5-Configuration-file) and make sure that all values of variables are correct
* The waterbody and inventory database must be placed in the root of the application. 
* The waterbody database can be generated from the application with a raster file.
    * Case 1: Download waterbody database. The folder called Files has the file, titled waterbody.7z. Open with [7z](http://www.7-zip.org/download.html?) and place file in the root of the application
    * Case 2: If you don't have the waterbody database file, it can be generated from a raster file. Please note that the file should be built with XLLCORNER and YLLCORNER, otherwise the application cannot calculate the coordinates well. For more information on how to build the waterbody database, see [here](https://github.com/teamcwrciat/occurrencesvalidation/wiki/4.2-Configuration)

The folder with the application and all dependencies should appear like:

![folder application](https://raw.githubusercontent.com/teamcwrciat/occurrencesvalidation/master/Wiki/rootfolder.png)

Now you can execute the application!
```
$ java -jar OccurrencesValidation.jar
```


## Recommendation ##

This app has been tested in an environment of production with 19 millions of records in a server with the following characteristics:

* CENTOS 7 (GNU/Linux 3.10)
* 32 GB RAM
* 24 Cores
* Java 7
