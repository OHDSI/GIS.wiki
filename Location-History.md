The LOCATION HISTORY table stores relationships to locations over time. 

Field|Required|Type|Description
:------------------|:--------|:------------|:----------------------------------
|location_id|Yes|integer|A foreign key to the location table.|
|relationship_type|No|varchar(50)|The type of relationship between location and entity |
|domain_id|Yes|varchar(50)|The domain of the entity which relating to the location. Either PERSON or CARE_SITE |
|entity_id|Yes|integer| The unique identifier for the entity. References either person_id or care_site_id, depending on domain_id |
|start_date|Yes|date| The date the relationship started |
|end_date|No|date| The date the relationship ended |


### Conventions

  * The domains which can relate to a location are limited to PERSON and CARE_SITE
  * domain_id specifies which table the entity_id refers to
 * A location, or place, never changes, only the way in which other entities relate to it. A single location can have multiple relationships to different entities
 * For PERSON relationships, the relationship_type allows multiple types of relationships, which currently include : 'residence', 'employer', 'education' 
 * Relationship_type for CARE_SITE will be left NULL until use cases develop 

