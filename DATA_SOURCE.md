The DATA SOURCE table records metadata about external data sets. 

Field|Required|Type|Description
:------------------|:--------|:------------|:----------------------------------
|data_source_id|Yes|integer|A system-generated unique identifier for each data source.|
|source_name|Yes|integer|The name of the data source|
|source_description|No|varchar(100)|A short description of the data source. |
|document_url|No|varchar(100)| A link to documentation for the data source.  |
|document_name|No|varchar(100)| The document or file name of the documentation for the data source. |
|version|No|varchar(50)| Specifies which version or release of the source data was used. |
|collection_start_date|No|date| The date the data started being collected.|
|collection_end_date|No|date| The date the data ended being collected. |
|timeframe_concept_id|No|integer| A foreign key to a Standard Concept ID of time intervals in the Standardized Vocabularies. Used in conjunction with timeframe_value to specify the length of time the data represents. |
|timeframe_value|No|float| A numeric qualifier used in conjunction with timeframe_concept_id to specify the length of time the data represents. |
|subject_concept_id|Yes|integer| A foreign key to a Concept in the Standard Vocabularies that refers to the subject of the data, what each row represents. |
|subject_source_value|No|varchar(50)|The source value associated with the content of the subject_concept_id |
|last_updated_date|No|date|The date of the last edit of the data set |