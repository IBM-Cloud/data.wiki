The IBM SQL Query service offers geospatial analysis capability through its integrated SQL/MM Spatial functions. Geospatial data availability has increased dramatically in the last decade, and taxicab companies, public transportation agencies, and bike-share consortia have made their datasets available for public consumption. This article shows how SQL Query's geospatial capabilities can be used to analyze a bike-share data from [FordGo Bike](https://www.fordgobike.com/system-data) in San Francisco. All the visualizations in this article were generated using a Jupyter notebook within IBM Watson Studio. The visualization notebook can be found [here](https://dataplatform.ibm.com/analytics/notebooks/v2/6ae6681d-19a8-41e1-bfd2-576269eb29e6/view?access_token=18426254e9246dba09dc997f112b94d94a0b97c5c40f6873e4ecc4bffcb698d1).

## Step 1: Upload the data to IBM Cloud Object Storage (COS)
Use the CLI to upload the 2017 data to IBM Cloud Object Storage (COS), as described in the COS documentation:

1. Download the data to local machine: `wget https://s3.amazonaws.com/fordgobike-data/2017-fordgobike-tripdata.csv`

1. Create a new bucket: `aws --endpoint-url=http://s3.us-south.objectstorage.softlayer.net s3api create-bucket --bucket fordgo-bike`

1. Upload the data to the bucket: `aws --endpoint-url=http://s3.us-south.objectstorage.softlayer.net s3api put-object --bucket fordgo-bike --key 2017-fordgo-bike.csv --body 2017-fordgobike-tripdata.csv`

## Step 2: Sign up to use the SQL Query service
Click [here](https://www.ibm.com/blogs/bluemix/2018/04/introducing-ibm-cloud-sql-query/) for information about how to begin using the SQL Query service.

## Step 3: Analyze the data
Use the SQL Query service to analyze the FordGo bike data.  

### Example 3.1: Number of rentals per day
The following query returns the number of rentals for each day:

```sql
SELECT cast(start_time AS DATE), COUNT(*)
 FROM cos://us-south/fordgo-bike/2017-fordgo-bike.csv
 GROUP BY cast(start_time AS DATE)
```
The result, represented graphically, looks like this:

[[/images/rentalsByTime.png|Rentals By Time]]

As you can see, there are fewer rentals on the weekends than on workdays.

### Example 3.2: Distance between pickup and drop-off
The following query returns the distances between the pickup and drop-off points (not the total distance actually traveled by the bike) for trips that lasted longer than 600 seconds (10 minutes).

```sql
SELECT ST_Distance(
  ST_Point(end_station_longitude, end_station_latitude), 
  ST_Point(start_station_longitude, start_station_latitude)
 )
 FROM cos://us-south/fordgo-bike/2017-fordgo-bike.csv
 WHERE duration_sec > 600.0
```
The latitude and longitude of the pickup and dropoff stations are specified in the corresponding columns of the input table. The ST_Point function creates a geospatial point based on the specified longitude and latitude. The distribution of the distances between pickup and drop-off points, in meters, looks like this:

[[/images/distanceHistogram.png|Distance Histogram]]

### Example 3.3: Speed between pickup and drop-off
The following query determines the speed of the trip between pickup and drop-off points (not the speed actually traveled by the bike, which might have taken an indirect route):
```sql
SELECT 2.23694 * ST_Distance(
  ST_Point(end_station_longitude, end_station_latitude), 
  ST_Point(start_station_longitude, start_station_latitude)
 ) /
 duration_sec
 FROM cos://us-south/fordgo-bike/2017-fordgo-bike.csv
 WHERE duration_sec > 600.0
```

The resulting speed histogram looks like this:

[[/images/speedHistogram.png|Speed Histogram]]

### Spatial Aggregates
A powerful method for analyzing spatial data is to use spatial aggregates, that is, the density of activities or events based on their spatial locality. SQL Query provides spatial aggregates through the use of [geohashes](https://en.wikipedia.org/wiki/Geohash), which belong to the family of functions called [space-filling curves](https://en.wikipedia.org/wiki/Space-filling_curve). You can read more about the geohashing capabilities of SQL Query [here](https://www.ibm.com/support/knowledgecenter/en/SS6NHC/com.ibm.swg.im.dashdb.analytics.doc/doc/geo_geohashes.html).

### Example 3.4: Heatmap of pickup stations
Here's a simple example of a query that can be used to create a heatmap of the pickup stations. (In such a map, stations with a high number of pickups are indicated as being "hot".)

```sql
SELECT 
	AVG(ST_Distance(
	ST_Point(end_station_longitude, end_station_latitude), 
	ST_Point(start_station_longitude, start_station_latitude))
	) AS avgDistance, 
	ST_X(ST_BoundingBoxCenter(ST_Envelope(ST_GeohashDecode(geohash)))) as lon, 
	ST_Y(ST_BoundingBoxCenter(ST_Envelope(ST_GeohashDecode(geohash)))) AS lat,
	count(*) as count
	FROM (
		SELECT end_station_longitude, end_station_latitude, 
			start_station_longitude, start_station_latitude, 
			cast(ST_ContainingGeohash(ST_Point(start_station_longitude, start_station_latitude), 300) as string) as geohash 
			FROM cos://us-south/fordgo-bike/2017-fordgo-bike.csv
		)
	GROUP BY geohash 
	ORDER BY count DESC
```

This is a nested query:
* The inner SELECT statement uses the ST_ContainingGeohash function to compute the geohash on the pickup locations with a depth of 300 meters. 
* The outer SELECT statement groups the results of the inner query by the computed geohash and then obtains the centroid latitude and longitude of the decoded geohash. 

A geohash can be decoded as a bounding box and the bounding box center can be computed using the ST_BoundingBoxCenter function. The ST_X and ST_Y functions obtain the longitude and latitude of the point. Note that the output of the ST_ContainingGeohash function must be cast from a double precision value to a string value. 

The results of this query can be plotted on a map, as shown below.

[[/images/pickupHeatmap.png|Pickup Heatmap]]

### Example 3.5: Heatmap of pickup stations with dropoff in West SoMa
Now, let's add a filter to the previous query to create a heatmap of the pickups that resulted in a dropoff that was in the West South of Market (West SoMa) region of San Francisco:

```sql
SELECT 
	ST_X(ST_BoundingBoxCenter(ST_Envelope(ST_GeohashDecode(geohash)))) as lon, 
	ST_Y(ST_BoundingBoxCenter(ST_Envelope(ST_GeohashDecode(geohash)))) AS lat, 
	count(*) as count
	FROM
	(
		SELECT cast(ST_ContainingGeohash(ST_Point(start_station_longitude, start_station_latitude), 300) as string) as geohash
		FROM
		(
			SELECT *
 			FROM cos://us-south/fordgo-bike/2017-fordgo-bike.csv
 			WHERE ST_Contains(
 				ST_WKTToSQL('POLYGON((-122.40860762012642 37.77374612822614,-122.39933790577095 37.78080153080003,-122.40135492695015 37.78226001560904,-122.39663423908394 37.78554998030738,-122.39980997455757 37.78802583654012,-122.41324247730415 37.77734175406139,-122.40860762012642 37.77374612822614))'), 
 				ST_Point(end_station_longitude, end_station_latitude))
  			AND
 				ST_Contains(
 					ST_WKTToSQL('POLYGON((-122.40860762012642 37.77374612822614,-122.39933790577095 37.78080153080003,-122.40135492695015 37.78226001560904,-122.39663423908394 37.78554998030738,-122.39980997455757 37.78802583654012,-122.41324247730415 37.77734175406139,-122.40860762012642 37.77374612822614))'), 
 					ST_Point(start_station_longitude, start_station_latitude)) = FALSE
		)
	)
	GROUP BY geohash 
	ORDER BY count DESC
```

This is a double nested query:
* The innermost SELECT statement filters the data by constraining the ending location to be West SoMa (which is represented by the polygon in the WKT format). An additional filter of the starting location of that trip not being SoMa is applied to not consider any trips that both start and end in that region. Note the functions ST_WKTToSQL and ST_Contains:
  * ST_WKTToSQL converts the WKT formatted geometry to an inner representation of SQL. 
  * ST_Contains checks whether the second geometry is contained in the first geometry. In this case, the second geometry is a point constructed by the ST_Point function. 
* The second SELECT statement calculates the geohash of the start location of each trip.
* The outermost SELECT statement obtains the bounding box centroid and the counts after grouping by the geohash. 

The resulting heatmap shows the popular regions where the pickups happen for which the destination is West SoMa:

[[/images/heatmapPickupsForDropoff.png|West SoMa Pickup Heatmap]]

### Example 3.6: Heatmap of pickup stations for San Francisco-to-Oakland trips
Finally, let's create a heatmap of the pickup stations for trips that start in San Francisco and end in Oakland. The query is very similar to the previous one:

```sql
SELECT 
	ST_X(ST_BoundingBoxCenter(ST_Envelope(ST_GeohashDecode(geohash)))) as lon, 
	ST_Y(ST_BoundingBoxCenter(ST_Envelope(ST_GeohashDecode(geohash)))) AS lat, 
	count(*) as count
	FROM
	(
		SELECT cast(ST_ContainingGeohash(ST_Point(start_station_longitude, start_station_latitude), 300) as string) as geohash
		FROM
		(
			SELECT *
 			FROM cos://us-south/fordgo-bike/2017-fordgo-bike.csv
 			WHERE ST_Contains(
 				ST_WKTToSQL('POLYGON((-122.52237376175805 37.694787532414516,-122.32599314652367 37.69696081369437,-122.37268504105492 37.81856285740989,-122.54297312699242 37.800118273267934,-122.52237376175805 37.694787532414516))'), 
 				ST_Point(start_station_longitude, start_station_latitude))
  			AND
 			ST_Contains(
 				ST_WKTToSQL('POLYGON((-122.32599314652367 37.75018630249916,-122.11175974808617 37.759958254553815,-122.13785227738305 37.929133575150146,-122.35895213089867 37.915050457703245,-122.32599314652367 37.75018630249916))'), 
 				ST_Point(end_station_longitude, end_station_latitude))
		)
	)
	GROUP BY geohash 
	ORDER BY count DESC
```

The resulting heatmap is shown below:

[[/images/heatmapPickupsForDropoffInOakland.png|Oakland Pickup Heatmap]]