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
* validation_content_hybrid: List of values allowed in the field is_hybrid. By default is: 0,1,null
* validation_content_ns: List of values allowed in the field ns. By default is: N,S,null
* validation_content_ew: List of values allowed in the field ew. By default is: E,W,null
* validation_content_regexp_coords: Regular expression for validate coordinates. By default is: (-)?(\d)+(.(\d)+)?
* geocoding_threshold: maximum value uncertainty for geocoding. By default is: 1000
* geocoding_google_url_send_xml: Url for Google Maps API in xml format. By default is:  https://maps.googleapis.com/maps/api/geocode/xml?sensor=false&
* geocoding_google_url_send_json: Url for Google Maps API in json format. By default is: https://maps.googleapis.com/maps/api/geocode/json?sensor=true&
* geocoding_google_key: Google Maps API Key for many request
* geocoding_google_client: Client allowed for use of the Google Key
* geocoding_database_world: File name of the database of water body. By default is: waterbody.db
* geocoding_database_world_conf: Table name of configuration into water body database. By default is: conf
* geocoding_database_world_max_column: Max columns for the every table into water body database. By default is: 99999
* geocoding_database_world_table: Name of tables that contains values. By default is: waterbody
* geocoding_database_world_earth: Value for earth, otherwise the application send notification. By default is : 1
* tnrs_url_base: API's url for TNRS web service. By default is: http://tnrs.iplantc.org/tnrsm-svc/matchNames?
* taxonstand_rscript_path: Path of R. In windows by default is: C:\Program Files\R\R-3.1.2\bin\Rscript.exe
* taxonstand_function_name: Name of function in R for use Taxonstand. By default is: TPLck
* taxonstand_function_parameters: Start parameters for the function of taxonstand. By default is: ,corr=TRUE,