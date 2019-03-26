The LOCATION TO AREA maintains relationships between locations (points) and areas (polygons). This table is purely for efficiency purposes so that we don't need to recalculate these static relationships.

Field|Required|Type|Description
:------------------|:--------|:------------|:----------------------------------
|location_id|Yes|integer|A foreign key to the location table.|
|area_id|Yes|integer| A foreign key to the area table.|


### Conventions

  * Each distinct (location, area) pair should only exist once in the table. 