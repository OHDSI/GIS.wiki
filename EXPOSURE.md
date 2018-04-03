Field|Required|Type|Description
:------------------|:--------|:------------|:----------------------------------
|exposure_id|Yes|integer|A foreign key to the location table.|
|person_id|Yes|integer|The type of relationship between location and entity. |
|exposure_concept_id|Yes|integer|The domain of theted to the location. Either PERSON or CARE_SITE. |
|exposure_start_date|Yes|date| The unique identifier for the entity. depending on domain_id. |
|exposure_end_date|No|date| The date the relationship started. |
|value_as_number|No|float| The date the relationship ended. |
|value_as_concept_id|No|integer| The date the relationship ended. |
|unit_concept_id|No|integer| The date the relationship ended. |
|unit_source_value|No|varchar(50)| The date the relationship ended. |
|exposure_source_concept_id|No|integer| The date the relationship ended. |
|exposure_source_value|No|varchar(50)| The date the relationship ended. |
|data_source_id|No|integer| The date the relationship ended. |
|link_operator_concept_id|No|integer| The date the relationship ended. |
|link_scope_concept_id|No|integer| The date the relationship ended. |
|link_numeric_qualifier|No|float| The date the relationship ended. |
|link_source_value|No|varchar(50)| The date the relationship ended. |