The POLYGON SOURCE table persists the information to access locally stored polygons. 

Field|Required|Type|Description
:------------------|:--------|:------------|:----------------------------------
|polygon_source_id|Yes|integer|A unique identifier for the table.|
|area_type_id|No|integer|Specifies the subject of the polygons. Counties, blocks, etc.|
|area_type_name|No|integer| (needed?) To specify name when id not available|
|alt_path|No|integer| Takes precedence over global shapefile repository path if populated.|
|layer|Yes|integer| Name of the layer. Needed for readOGR function|
|polygon_id_col|Yes|integer| Specifies which data column in the shapefile is the matching identifier. |
|data_source_id|No|integer| TBD |


### Conventions

  * For now, we are only considering polygons in the form of shapefiles. Given the versatility of OGR, we could allow other files form and add polygon_type column to specify shapefile vs. geojson etc. 