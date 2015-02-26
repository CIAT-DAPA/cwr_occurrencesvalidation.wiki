The configuration file contains the parameters for the application, which can be changed in some cases. The configuration file has some important characteristics:

* Comment line start with #
```
#This is a comment
```
* The variables order is: 
```
name = value
```
* The list values are split with comma
```
name = value1,value2,value3
```
* The Dictionary for can traduce should be
```
dictionary = value1|translate1,value2|translate2
```

See some variables from configuration file and their meaning

* currie_server: Database server name
* currie_schema_base: Database name of information database. By default is: information_schema
* currie_schema_gapanalysis: Database name in the server. 
* currie_user: User database
* currie_password: Password database
* validation_fields_mandatory: List of fields mandatory to review. By default: filename,username,provider_institute_id,field_collected_data,data_public_access,citation,source
* validation_content_availability: List of values allowed in the field availability. By default: 0,1,null
* validation_content_source: List of values allowed in the field source. By default: G,H
* validation_content_cult: List of values allowed in the field cult. By default: weedy,cultivated,wild,null
* validation_content_origin: List of values allowed in the field origin. By default: native,non-native,introduced,null
* validation_content_hybrid: List of values allowed in the field is_hybrid. By default: 0,1,null
* validation_content_ns: List of values allowed in the field ns. By default: N,S,null
* validation_content_ew: List of values allowed in the field ew. By default: E,W,null
* validation_content_regexp_coords: Regular expression to validate coordinates. By default: (-)?(\d)+(.(\d)+)?
* validation_translate_origin= Dictionary for translate some values of origin_stat
* geocoding_threshold: maximum value uncertainty for geocoding. By default: 5000
* geocoding_google_url_send_xml: Url for Google Maps API in xml format. By default:  https://maps.googleapis.com/maps/api/geocode/xml?sensor=false&
* geocoding_google_url_send_json: Url for Google Maps API in json format. By default: https://maps.googleapis.com/maps/api/geocode/json?sensor=true&
* geocoding_google_key: Google Maps API Key for many requests
* geocoding_google_client: Client allowed to use the Google Key
* geocoding_database_world: File name of the database of water body. By default: waterbody.db
* geocoding_database_world_conf: Table name of configuration into water body database. By default: conf
* geocoding_database_world_max_column: Max columns for the every table into water body database. By default: 99999
* geocoding_database_world_table: Name of tables that contains values. By default: waterbody
* geocoding_database_world_earth: Value for land, otherwise the application will send an error. By default: 1
* tnrs_url_base: API's url for TNRS web service. By default: http://tnrs.iplantc.org/tnrsm-svc/matchNames?
* taxonstand_rscript_path: Path of R. In windows by default: C:\Program Files\R\R-3.1.2\bin\Rscript.exe
* taxonstand_function_name: Name of function in R for using Taxonstand. By default: TPLck
* taxonstand_function_parameters: Start parameters for the function of taxonstand. By default: ,corr=TRUE,
* log_ext_review: extension file for data review
* log_ext_sql: extension file for querys
* summary_fields_values: list of fields for detail every value in summary
* summary_fields_nulls: list of fields for indicate count of nulls values