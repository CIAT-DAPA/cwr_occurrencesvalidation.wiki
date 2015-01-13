The application and the libs can be download from the [last release](https://github.com/teamcwrciat/occurrencesvalidation/releases), however is necessary that you know the next:

* The occurrences, countries and metadata are save into a database of [My Sql](http://dev.mysql.com/downloads/mysql/) 
    * The Scripts for the tables are in the folder called Files
* Review the [configuration file](https://github.com/teamcwrciat/occurrencesvalidation/wiki/5-Configuration-file) and make sure that all values of variables are correct
* You need to put the waterbody database in the root of application. If you don't have the waterbody database, you could generate this from application, but you should have a raster file for to do that.
    * Case 1: Download waterbody database. The folder called Files has the file, his name is waterbody.7z. You need decompress with [7z](http://www.7-zip.org/download.html?) and later you should put that file in the root of the application
    * Case 2: If you don't have the database file, you would generate it from a raster file. Please note that the file should be built with XLLCORNER and YLLCORNER, otherwise the application cannot calculate good the coordinates. You can see how to build the waterbody database [here](https://github.com/teamcwrciat/occurrencesvalidation/wiki/4.2-Configuration)

You should have a folder with the application and all dependencies how it:
![folder application](https://raw.githubusercontent.com/teamcwrciat/occurrencesvalidation/master/Wiki/rootfolder.png)

Now you can execute the application
```
$ java -jar ImporterTables.jar
```

# Important

Execute all steps in order

