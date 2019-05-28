The LOCATION TO AREA maintains relationships between locations (points) and areas (polygons). This table is purely for efficiency purposes so that we don't need to recalculate these static relationships.

Field|Required|Type|Description
:------------------|:--------|:------------|:----------------------------------
|location_id|Yes|integer|A foreign key to the location table.|
|area_type_id|No|integer| Specifies the geography type. Tract vs. County etc. |
|area_id|Yes|integer| A foreign key to the area table.|
|relationship_id|No|integer| How relationship was determined. Point-in-polygon vs. ID match, etc.|


### Conventions

  * TODO