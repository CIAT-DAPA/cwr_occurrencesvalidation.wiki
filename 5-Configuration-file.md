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

See some variables from configuration file and their meaning:

* currie_server: Database server name
* currie_schema_base: Database name of information database. By default is: information_schema
* currie_schema_gapanalysis: Database name in the server. 
* currie_table_temp_occurrences: Table name of the temp table
* currie_table_metadata: Table name of the table for the metadata
* currie_table_countries: Table name of the table for the temp countries 
* currie_user: User database
* currie_password: Password database
* validation_fields_mandatory: List of fields mandatory to review. By default: filename, username, provider_institute_id, field_collected_data, data_public_access, citation, source
* validation_fields_content: List of the fields to review content. By default: availability@0,1,null|, source@G,H, is_hybrid@0,1,null
* validation_content_cult: List of values allowed in the field cult. By default: weedy, cultivated, wild, null
* validation_content_origin: List of values allowed in the field origin. By default: native, naturalised, naturalized, non-native, introduced, null
* validation_content_ns: List of values allowed in the field ns. By default: N,n,S,s,null
* validation_content_ew: List of values allowed in the field ew. By default: E,e,W,w,null
* validation_content_regexp_coords: Regular expression to validate coordinates. By default: (-)?(\d)+(.(\d)+)?
* validation_translate_origin= Dictionary to translate some values of origin_stat
* geocoding_threshold: maximum value uncertainty for geocoding. By default: 5000
* geocoding_google_url_send_xml: Url for Google Maps API in xml format. By default:  https://maps.googleapis.com/maps/api/geocode/xml?sensor=false&
* geocoding_google_url_send_json: Url for Google Maps API in json format. By default: https://maps.googleapis.com/maps/api/geocode/json?sensor=true&
* geocoding_google_key: Google Maps API Key for many requests
* geocoding_google_client: Client allowed to use the Google Key
* geocoding_database_world: File name of the database of water body. By default: waterbody.db
* geocoding_database_world_conf: Table name of configuration into water body database. By default: conf
* geocoding_database_world_max_column: Max columns for the every table into water body database. By default: 1000
* geocoding_database_world_table: Name of tables that contains values. By default: waterbody
* geocoding_database_world_earth: Value for land, otherwise the application will send an error. By default: 1
* tnrs_url_base: API's url for TNRS web service. By default: http://tnrs.iplantc.org/tnrsm-svc/matchNames?
* taxonstand_rscript_path: Path of R. In windows by default in windows: C:\Program Files\R\R-3.1.2\bin\Rscript.exe . By default in linux: /usr/lib64/R/bin/Rscript
* taxonstand_function_name: Name of function in R for using Taxonstand. By default: TPLck
* taxonstand_function_parameters: Start parameters for the function of taxonstand. By default: ,corr=TRUE,
* log_ext_review: extension file for data review
* log_ext_sql: extension file for querys
* summary_fields_values: list of fields for detail every value in summary
* summary_fields_nulls: list of fields for indicate count of nulls values
* compare_table_name: Table name of the tablo to compare values in the summarys. By default: cwr_occurrences
* compare_fields: It is a list of fields to compare between both tables, temp and current occurrences. By default: 'final_lat', 'final_lon', 'final_country', 'taxon_final'
* compare_geographic_fields: List of the geographic fields to compare. By default final_lat, final_lon, final_country
* compare_taxa_fields:  List of the taxonomy fields to compare. By default taxon_final, f_x1_genus, f_x1_sp1, f_x1_rank1, f_x1_sp2, f_x1_rank2, f_x1_sp3
* compare_prefix_temporal: Short name of the temp table for the occurrences. By default: t
* compare_prefix_occurrence: Short name of the current occurrences. By default: o
* origin_stat_database: File name of the inventory database. By default: origin_stat_inventory.db
* origin_stat_database_table: Table name that has information. By default: distribution
* origin_stat_native: native
* origin_stat_non-native: introduced
* grin_url_base: API url of the grin web service. By default: http://www.ars-grin.gov/~sbmljw/cgi-bin/tax_dave.pl?
* conf_re_accents_er: áàäéèëíìïóòöúùuñÁÀÄÉÈËÍÌÏÓÒÖÚÙÜÑçÇ
* conf_re_accents_ok: aaaeeeiiiooouuunAAAEEEIIIOOOUUUNcC
* quality_fields: is_hybrid,availability,filename,username,provider_institute_id,field_collected_data,data_public_access,citation,source,final_cult_stat,final_origin_stat,coord_source,taxon_final,f_x1_genus,f_x1_sp1,f_x1_rank1,f_x1_sp2,f_x1_rank2,f_x1_sp3,final_lat,final_lon,final_country