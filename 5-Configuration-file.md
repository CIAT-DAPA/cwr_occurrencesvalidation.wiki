The configuration file contains the parameters for the application, It can change in some cases. The configuration file has some aspects important:

* Comment line start with #
```
#It is a comment
```
* The variables order is: 
```
name = value
```
* The list values are split with comma
```
name = value1,value2,value3
```

See some variables from configuration file and their meaning

* currie_server: Database server name
* currie_schema_base: Database name of information database. By default is: information_schema
* currie_schema_gapanalysis: Database name in the server. 
* currie_user: User database
* currie_password: Password database
* validation_fields_mandatory: List of fields mandatory to review. By default is: filename,username,provider_institute_id,field_collected_data,data_public_access,citation,source
* validation_content_availability: List of values allowed in the field availability. By default is: 0,1,null
* validation_content_source: List of values allowed in the field source. By default is: G,H
* validation_content_cult: List of values allowed in the field cult. By default is: weedy,cultivated,wild,null
* validation_content_origin: List of values allowed in the field origin. By default is: native,non-native,introduced,null
validation_content_hybrid=0,1,null
validation_content_ns=N,S,null
validation_content_ew=E,W,null
validation_content_regexp_coords=(-)?(\d)+(.(\d)+)?
geocoding_threshold=1000
geocoding_google_url_send_xml=https://maps.googleapis.com/maps/api/geocode/xml?sensor=false&
geocoding_google_url_send_json=https://maps.googleapis.com/maps/api/geocode/json?sensor=true&
geocoding_google_key=Qcx8oSMdJjJzPgNHcy_91yErynY=
geocoding_google_client=gme-centrointernacional
geocoding_database_world=waterbody.db
geocoding_database_world_conf=conf
geocoding_database_world_max_column=99999
geocoding_database_world_table=waterbody
geocoding_database_world_earth=1
tnrs_url_base=http://tnrs.iplantc.org/tnrsm-svc/matchNames?
taxonstand_rscript_path=C:\Program Files\R\R-3.1.2\bin\Rscript.exe
taxonstand_function_name=TPLck
taxonstand_function_parameters=,corr=TRUE,