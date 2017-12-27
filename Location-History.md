The LOCATION HISTORY table stores relationships to locations over time. 

Field|Required|Type|Description
:------------------|:--------|:------------|:----------------------------------
|location_id|Yes|integer|A foreign key to the location table.|
|relationship_type|No|varchar(50)|The type of relationship between location and entity |
|domain_id|Yes|varchar(50)|The domain of the entity which relating to the location. Either PERSON or CARE_SITE |
|entity_id|Yes|integer| The unique identifier for the entity. References either person_id or care_site_id, depending on domain_id |
|start_date|Yes|date| The date the relationship started |
|end_date|No|date| The date the relationship ended |
