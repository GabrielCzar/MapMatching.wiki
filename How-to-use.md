### Required
- City OSM (Open Street Map) in PBF (protocol buffer) format. [See](http://download.bbbike.org/osm/bbbike/)
- City Poly (city_name.poly) with dimensions from City OSM. [Example](http://download.bbbike.org/osm/bbbike/Beijing/Beijing.poly)
- Table with content in Postgres Database, with the following attributes:
	- natural_id
	- timestamp
	- longitude
	- latitude
- Table to save the matched points, with the following attributes:
	- natural_id
	- longitude
	- latitude
	- timestamp
	- edge_id
	- geometry (Point)

### How to use

1. The City OSM must be found inside the ```root``` folder.
2. The City Poly must be found inside the ```root``` folder or created value dynamically. 
3. In ```src/main/resources/config.properties``` change to specific database connection
4. In ```src/main/java/matching/App.java``` change the table name, osm file, osm poly and ghLocation to specific location
5. In ```src/main/java/matching/App.java``` is a example how to use