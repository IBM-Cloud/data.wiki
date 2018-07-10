This article shows you how to use SQL Query to analyze geospatial data. It demonstrates SQL Query's geospatial capabilities through a series of example queries on two geospatial data sets:
* Point data for hospitals
* Polygon data for counties

These data sets are publicly available on Cloud Object Storage (COS)

## Points in a polygon
A common spatial task is to find which polygon contains a particular point, or which points are contained within a particular polygon, for example:

* Which service territory contains a specified location
* Which risk (fire, flood, hurricane) polygons contain a customer location
* Which retail outlets are contained within a specified polygon

Here are some examples of spatial functions you can use for points in polygon queries:

* **`ST_Contains(geom1, geom2)`**   This returns `TRUE` if the `geom2` values are completely contained within the polygons specified by `geom1`.
* **`ST_Within(geom1, geom2)`**   This returns `TRUE` if the `geom1` values are within the polygons specified by `geom2`.
* **`ST_Intersects(geom1, geom2)`**   This returns `TRUE` if the `geom1` and `geom2` intersect spatially in any way, that is, if they touch, cross, or contain each other.

The following examples all query a table of counties to identify the name of the county that contains a particular point:

```sql
SELECT NAME 
FROM cos://us-geo/sql/counties.parquet STORED AS PARQUET 
WHERE 
ST_Contains(ST_WKTToSQL(shape_WKT), ST_Point(-74.237, 42.037))

SELECT NAME
FROM cos://us-geo/sql/counties.parquet STORED AS PARQUET
WHERE
ST_Within(ST_Point(-74.237, 42.037), ST_WKTToSQL(shape_WKT))

SELECT NAME
FROM cos://us-geo/sql/counties.parquet STORED AS PARQUET
WHERE
ST_Intersects(ST_WKTToSQL(shape_WKT), ST_Point(-74.237, 42.037))
```

Each of these queries returns the same answer:  `[Ulster]`

You can use the following queries to find the hospitals that are located within a specified polygon. The polygon is defined as a constant using the [well-known text(WKT)](https://en.wikipedia.org/wiki/Well-known_text) representation. The polygon definition consists of a character string `POLYGON` followed by the pairs of *x,y* coordinates separated by a comma. The individual `x` and `y` values are separated by a space. The entire list of coordinate pairs must be in parantheses.

```sql
SELECT name
FROM cos://us-geo/sql/hospitals.parquet STORED AS PARQUET
WHERE
ST_Contains(ST_WKTToSQL('POLYGON ((-74.0 42.0, -73.0 42.0, -73.0 43.0, -74.0 43.0, -74.0 42.0))'), ST_WKTToSQL(location))

SELECT name 
FROM cos://us-geo/sql/hospitals.parquet STORED AS PARQUET 
WHERE ST_Within(ST_WKTToSQL(location), ST_WKTToSQL('POLYGON ((-74.0 42.0, -73.0 42.0, -73.0 43.0, -74.0 43.0, -74.0 42.0))'))

SELECT name 
FROM cos://us-geo/sql/hospitals.parquet STORED AS PARQUET 
WHERE ST_Intersects(ST_WKTToSQL(location), ST_WKTToSQL('POLYGON ((-74.0 42.0, -73.0 42.0, -73.0 43.0, -74.0 43.0, -74.0 42.0))'))
```
Each of these queries returns the same list of 21 hospitals:
```
Marshall Hospital
Southwestern Medical Center
Hillcrest Hospital
Saint Lukes Hospital
Adventist Home
.
.
.
```

## Spatial joins

Just as queries can join two tables on the relationship values in character and numeric columns, spatial functions can be used to join tables on the relationship of spatial values in table columns. This capability is very important for business intelligence and spatial analytic applications such as risk analysis and demographic analysis. 

In the following example, the list of counties and list of hospitals are stored in separate tables. The following query returns all hospitals in Dutchess county.

```sql
SELECT c.NAME, h.name 
FROM cos://us-geo/sql/counties.parquet STORED AS PARQUET AS c, cos://us-geo/sql/hospitals.parquet STORED AS PARQUET AS h 
WHERE c.NAME = 'Dutchess' 
AND ST_Intersects(ST_WKTToSQL(c.shape_WKT), ST_WKTToSQL(h.location))
```
This query returns a list of eight hospitals:

```
| Hospital Name | County Name |
| ---- | ---- |
| Hudson River State Hospital | Dutchess |
| Vassar Brothers Hospital | Dutchess |
| Bowne Hospital | Dutchess |
| Harlem Valley State Hospital | Dutchess |
| Matteawan State Hospital | Dutchess |
| New York State Hospital | Dutchess |
| Saint Francis Hospital | Dutchess |
| United States Veterans Hospital | Dutchess |
```

You can also use the `SQL JOIN ... ON` notation, which is equivalent to a spatial predicate in the `WHERE` clause:

```sql
SELECT h.name, c.NAME
FROM cos://us-geo/sql/counties.parquet STORED AS PARQUET AS c
JOIN cos://us-geo/sql/hospitals.parquet STORED AS PARQUET AS h
ON c.NAME = 'Dutchess'
AND ST_Intersects(ST_WKTToSQL(h.location), ST_WKTToSQL(c.shape_WKT))
```

By slightly modifying the query, it can be made to identify the hospital and return the name of the county in which it is located:

```sql
SELECT c.NAME, h.name
FROM cos://us-geo/sql/hospitals.parquet STORED AS PARQUET AS h, cos://us-geo/sql/counties.parquet STORED AS PARQUET AS c
WHERE ST_Intersects(ST_WKTToSQL(h.location), ST_WKTToSQL(c.shape_WKT))
AND h.name = 'Vassar Brothers Hospital'
```
This query returns a single answer: `"Vassar Brothers Hospital", "Dutchess"`

You can use spatial joins in conjunction with additional predicates and aggregation to address specific business problems. 
The following example lists all the hospitals within each county of New York state, qualifying by the state name in the counties table.

```sql
SELECT c.NAME, h.name
FROM cos://us-geo/sql/counties.parquet STORED AS PARQUET AS c, cos://us-geo/sql/hospitals.parquet STORED AS PARQUET AS h
WHERE ST_Intersects(ST_WKTToSQL(h.location), ST_WKTToSQL(c.shape_WKT))
AND c.STATE_NAME='New York'
ORDER BY c.NAME, h.name
```

This query returns a list of the 230 hospitals in New York State:
```
| Hospital Name | County Name |
| ---- | ---- |
| Albany Hospital | Albany |
| Albany Hospital for Incurables | Albany |
| Albany Hospital Sanatorium | Albany | 
| Cohoes Memorial Hospital | Albany | 
| Saint Peters Hospital | Albany |
.
.
.
```
The same results can be obtained by rewriting the query using the state name field from the hospitals table:

```sql
SELECT c.NAME, h.name
FROM cos://us-geo/sql/hospitals.parquet STORED AS PARQUET AS h, cos://us-geo/sql/counties.parquet STORED AS PARQUET AS c
WHERE ST_Intersects(ST_WKTToSQL(h.location), ST_WKTToSQL(c.shape_WKT))
AND h.state='NY'
ORDER BY c.NAME, h.name
```
The following query lists the number of hospitals in each county of New York State:

```sql
SELECT c.NAME, COUNT(h.name) AS hospital_count
FROM cos://us-geo/sql/counties.parquet STORED AS PARQUET AS c, cos://us-geo/sql/hospitals.parquet STORED AS PARQUET AS h
WHERE ST_Intersects(ST_WKTToSQL(h.location), ST_WKTToSQL(c.shape_WKT))
AND c.STATE_NAME='New York'
GROUP BY c.NAME
```

This query returns 45 results:
```
| County_name | Hospital_count |
| ---- | ---- |
| Essex | 3 |
| Livingston | 1 |
| Orange | 4 |
| Herkimer | 1 |
| Queens | 19 |
.
.
.
```

To help identify counties in which the population is underserved by hospitals, an interesting metric might be the number of people per hospital in each county. The following query uses the population of each county in the year 2000:

```sql
SELECT c.NAME, COUNT(h.name) AS hospital_count, c.POP2000 AS Population, c.POP2000/COUNT(h.name) AS people_per_hospital
FROM cos://us-geo/sql/counties.parquet STORED AS PARQUET AS c, cos://us-geo/sql/hospitals.parquet STORED AS PARQUET AS h
WHERE c.STATE_NAME='New York'
AND ST_Intersects(ST_WKTToSQL(h.location), ST_WKTToSQL(c.shape_WKT))
GROUP BY c.NAME, c.POP2000
ORDER BY people_per_hospital DESC
```

This query returns 45 results:
```
| County_name | Hospital_Count | Population | People_per_hospital |
| ---- | ---- | ---- | ---- |
| Bronx | 9 | 1332650 | 148072 |
| Chautauqua | 1 | 139750 | 139750.0 |
| Oswego | 1 | 122377 | 122377.0 |
| Nassau | 11 | 1334544 | 121322|
| Queens | 19 | 2229379 | 117335|
.
.
.
```

With additional data such as the number of beds or doctors per hospital, you could more precisely measure health care capability.

## Window queries
A common task for mapping applications is to select objects that fall within a rectangular region, called a window. This can be done by using the ST_Intersects function and creating a polygon to represent window.

```sql
SELECT name
FROM cos://us-geo/sql/hospitals.parquet STORED AS PARQUET
WHERE ST_Intersects(ST_WKTToSQL(location), ST_WKTToSQL(
 'POLYGON ((-74.0 42.0, -73.0 42.0, -73.0 43.0, -74.0 43.0, -74.0 42.0))'))
```

## Distance queries
Another common type of spatial query is to find things within a specified distance of a particular location, for example:
* Finding all customers who are within 10 miles of a store
* Finding all ATMs that are within 500 meters of a person's current location
* Finding all competitive stores that are within 10 kilometers of a proposed store location

The primary spatial function used in such queries is ST_Distance, which computes the distance in meters between spatial values. 

```sql
SELECT name
FROM cos://us-geo/sql/hospitals.parquet STORED AS PARQUET
WHERE ST_Distance(ST_WKTToSQL(location), ST_Point(-74.237, 42.037)) < 46800
ORDER BY name
```
This query returns eight results:
```
Adventist Home
Bowne Hospital
Columbia Memorial Hospital
Firemens Home
Greene County Memorial Hospital
Hudson River State Hospital
Saint Francis Hospital
Vassar Brothers Hospital
```

A different way to query the same information is to use the ST_Buffer function, which creates a circular buffer around the given geometry and determines the desired geometries that are within that buffer. The parameters of the ST_Buffer function are a spatial geometry and a distance in meters that represents the buffer around that geometry. 

```sql
SELECT name
FROM cos://us-geo/sql/hospitals.parquet STORED AS PARQUET
WHERE
ST_Intersects(ST_WKTToSQL(location),
  ST_Buffer(ST_Point(-74.237, 42.037), 46800.0))
ORDER BY name
```

Continuing the previous examples, the distance from the specified point to each object within a 30 mile (or approx. 46800 meter) radius can be found with this query:

```sql
SELECT name, ST_Distance(ST_WKTToSQL(location), ST_Point(-74.237, 42.037)) AS distance
FROM cos://us-geo/sql/hospitals.parquet STORED AS PARQUET
WHERE ST_Distance(ST_WKTToSQL(location), ST_Point(-74.237, 42.037)) < 46800.0
ORDER BY distance
```
The results are:
```
| Name | distance (meters) |
| ---- | ---- |
| Greene County Memorial Hospital | 36634.88 |
| Adventist Home | 39014.09 |
| Hudson River State Hospital | 43362.54 |
| Saint Francis Hospital | 43786.58 |
| Bowne Hospital | 44319.48 |
| Columbia Memorial Hospital | 44533.58 |
| Firemens Home | 45066.09 |
| Vassar Brothers Hospital | 45525.13 |
```

Or, ST_Buffer can be used to compute the spatial relation and then determine the distance. 

```sql
SELECT name, ST_Distance(ST_WKTToSQL(location), ST_Point(-74.237, 42.037)) AS distance
FROM cos://us-geo/sql/hospitals.parquet STORED AS PARQUET
WHERE
  ST_Intersects(ST_WKTToSQL(location),
  ST_Buffer(ST_Point(-74.237, 42.037), 46800.0))
ORDER BY distance
```

Because the ST_Buffer function can be resource intensive, it is recommended that, when using ST_Buffer to query large numbers of geometries, you store the buffers in columns and operate on the computed buffers.

```sql
SELECT name, ST_Distance(ST_WKTToSQL(location), ST_WKTToSQL(
 'LINESTRING (-74.0 42.0, -73.0 42.0)'))
FROM cos://us-geo/sql/hospitals.parquet STORED AS PARQUET
WHERE ST_Intersects(ST_WKTToSQL(location), ST_Buffer(ST_WKTToSQL(
 'LINESTRING (-74.0 42.0, -73.0 42.0)'), 46800.0))
```
This query returns 31 results: 
```
| Name | Distance | 
| ---- | ---- |
| Avery Hospital | 38777.96 |
| Hartford Hospital | 38204.014 |
| Springfield Municipal Hospital | 39761.18 |
| The Noble Hospital | 23831.78 |
| Hudson River State Hospital | 29315.15 |
.
.
.
```
