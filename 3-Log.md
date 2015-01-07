The logs are files that contains the detail over event take place in the application. Every process save different information in this files, by this reason, every process will tell you what is thing that save in the log file. The logs have some types according to the origin:

## REGISTER_OK ##

All records are processed correctly are stored in this log file. The content of this file can change according to process or option selected in the application, for example: if you are executing the import process, this log would save the same row imported into database, by other hand if you are running some validation process, it would save the command for update the row.

## REGISTER_ERROR ##

When you are executing some process in the application and some records has a error, it is going to save in this log type. How the REGISTER_OK type, it change the content according to the process that you are executing, for example: if are running the import process, it would save the same row of source file, it is because you will need review and fix the records, by other hand if you are running the validation process, it will allow to see the problem with that register from database

## QUERY_ERROR ##

The application is going to advertise you when it has a problem with the database, however in this log type will save the query that try to run in the database, so you can validate which is the issue with that record. Regardless which is the process that you are executing, this file always has query from SQL