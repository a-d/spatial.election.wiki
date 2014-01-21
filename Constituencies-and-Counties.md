# Table of Contents

1. About Wahlkreise and Landkreise
2. Configuration and Visualization in QGIS Desktop
3. Setup for Postgres (+Postgis)
4. Derivation of _County_ <-> _Constituency_


## 1. About Wahlkreise and Landkreise

_[Description]_


## 2. Configuration and Visualization in QGIS Desktop

### Requirements

Available Layers
* [Wahlkreise](http://www.bundeswahlleiter.de/en/bundestagswahlen/BTW_BUND_13/wahlkreiseinteilung/kartographische_darstellung.html)
 * Download: [SHP](http://www.bundeswahlleiter.de/de/bundestagswahlen/BTW_BUND_13/wahlkreiseinteilung/wahlkreisgeometrie/Geometrie_Wahlkreise_18DBT_VG1000_ETRS89.zip)
 * Projection: **EPSG:3044 - ETRS89 / ETRS-TM32**
* [Landkreise](http://www.gadm.org/country)
 * Download [SHP](http://biogeo.ucdavis.edu/data/gadm2/shp/DEU_adm.zip)
 * Projection: **EPSG:4326 - WGS84**

### Visualization

![WahlkreiseNLandkreise](http://i.imgur.com/y85CXB4.png)

### Issues

![WahlkreisVLandkreis](http://i.imgur.com/m3YWplu.png)

1. _Wahlkreise_ and _Landkreise_ are not dependent, thus their areas are freely intersecting each other.
2. _Wahlkreise_ and _Landkreise_ show a different degree of accuracy in position and detail when it comes to border polygons.



## 3. Setup for Postgres (+Postgis)

1. Import shapefiles to the database _public_ schema.
 * _Landkreise_ -> "county"
 * _Wahlkreise_ -> "constituency"

2. Add a table "constituency_meta" to later add important meta information of _Wahlkreise_.
```-- Add tables for meta information
CREATE TABLE public.constituency_meta
(
  wkr_nr smallint NOT NULL,
  population bigint NOT NULL,
  CONSTRAINT prim PRIMARY KEY (wkr_nr)
);
INSERT INTO constituency_meta (SELECT wkr_nr, 1 FROM constituency);
```


3. Add two materialized SQL-Views (virtual tables) for intersections / dependencies between "county" and "constituency":
```-- delete old view
DROP MATERIALIZED VIEW IF EXISTS public.county_intersecting_constituency;

-- create area intersection view
CREATE MATERIALIZED VIEW public.county_intersecting_constituency AS 

 WITH intersections AS (
  SELECT lk.id_3 AS county_id,
	wktrns.wkr_nr AS constituency_id,
	CONCAT(lk.name_3, ' (', lk.name_1, ', ', lk.name_2, ')') AS county_label,
	wktrns.wkr_name AS constituency_label,
	ST_AREA(ST_INTERSECTION(ST_SetSRID(lk.geom,4326), wktrns.shape)::geography) AS area_intersection,
	ST_AREA(ST_SetSRID(lk.geom,4326)::geography) AS area_county,
	ST_AREA(wktrns.shape::geography) AS area_constituency
  FROM
	county lk
	JOIN (select wkr_nr, wkr_name, ST_Transform(ST_SetSRID(geom,3044), 4326) AS shape FROM constituency) AS wktrns
	ON ST_INTERSECTS(ST_SetSRID(lk.geom,4326), wktrns.shape))
	
 SELECT
	county_id,
	constituency_id,
	county_label,
	constituency_label,
	area_intersection,
	area_intersection / ((SELECT SUM(i.area_intersection) FROM intersections i WHERE i.county_id = intersections.county_id)) AS area_quota,
	area_county,
	area_constituency
 FROM intersections;

CREATE UNIQUE INDEX county_intersecting_constituency_unique
  ON public.county_intersecting_constituency (county_id, constituency_id);
```


## 4. Derivation of _County_ <-> _Constituency_

Once the constituency meta information about the population is added, you can fully use the county<->constituency dependency relation. Take Berlin for example:

 1) `select * from county_intersecting_constituency where county_label like '%Berlin%' order by area_intersection;`

 This request results in a join of intersecting counties and constituencies, with information about the area of the participate county, constituency and of course the intersection. A normalized intersection **"quota"** index is calculated, which defines the areal influence of a constituency to a county. The sum of all constituency "quota" of a county is 1.

```
county_id |	constituency_id	 |	county_label |	constituency_label		 |	area_intersection  |	area_intersection  |	area_constituency  |	area_county
----------+----------------------+-------------------+-----------------------------------+-------------------------+-----------------------+-----------------------+--------------------
141	  |	58    		 |	"Berlin"     |	"Oberhavel  Havelland II"	 |	  2803665.490080   |	0.00316685814074   |	2472931758.37186   |	885316816.471166
141	  |	63    		 |	"Berlin"     |	"Frankfurt (Oder)  Oder-[...]"   |	  5752379.328977   |	0.00649755449466   |	2405885789.94363   |	885316816.471166
141	  |	61    		 |	"Berlin"     |	"Potsdam  Potsdam-Mittel[...]"   |	  6948676.937887   |	0.00784882298049   |	 727030312.23901   |	885316816.471166
141	  |	62    		 |	"Berlin"     |	"Dahme-Spreewald  Teltow[...]"   |	  8343997.350849   |	0.00942489609776   |	3973353611.91130   |	885316816.471166
141	  |	59    		 |	"Berlin"     |	"Märkisch-Oderland  Barn[...]"   |	  8982614.974483   |	0.01014624157473   |	2864879802.60181   |	885316816.471166
141	  |	83    		 |	"Berlin"     |	"Berlin-Friedrichshain-K[...]"   |	 28018823.320075   |	0.03164843988671   |	  28018823.32007   |	885316816.471166
141	  |	75    		 |	"Berlin"     |	"Berlin-Mitte"			 |	 45474155.779447   |	0.05136497236676   |	  45474155.77944   |	885316816.471166
141	  |	82    		 |	"Berlin"     |	"Berlin-Neukölln"	   	 |	 50038162.639312   |	0.05652021015447   |	  51552590.88985   |	885316816.471166
141	  |	81    		 |	"Berlin"     |	"Berlin-Tempelhof-Schöne[...]"   |	 50911846.188703   |	0.05750707248545   |	  52138379.69080   |	885316816.471166
141	  |	86    		 |	"Berlin"     |	"Berlin-Lichtenberg"		 |	 54387933.428961   |	0.06143345928648   |	  54578186.82576   |	885316816.471166
141	  |	85    		 |	"Berlin"     |	"Berlin-Marzahn-Hellersd[...]"   |	 55587278.018553   |	0.06278816946519   |	  56213685.87850   |	885316816.471166
141	  |	80   		 |	"Berlin"     |	"Berlin-Charlottenburg-W[...]"   |	 64557831.259508   |	0.07292078680438   |	  64557831.25950   |	885316816.471166
141	  |	78   		 |	"Berlin"     |	"Berlin-Spandau  Charlot[...]"   |	 70910610.225396   |	0.08009651795193   |	  83642855.89283   |	885316816.471166
141	  |	77    		 |	"Berlin"     |	"Berlin-Reinickendorf"		 |	 77263528.269943   |	0.08727240619467   |	  84103703.05926   |	885316816.471166
141	  |	76    		 |	"Berlin"     |	"Berlin-Pankow"			 |	 90999372.170865   |	0.10278761984321   |	  95504666.59105   |	885316816.471166
141	  |	79    		 |	"Berlin"     |	"Berlin-Steglitz-Zehlend[...]"   |	102307387.695839   |	0.11556049918550   |	 106561169.57164   |	885316816.471166
141	  |	84    		 |	"Berlin"     |	"Berlin-Treptow-Köpenick"	 |	162026255.436742   |	0.18301547308679   |	 167319473.44736   |	885316816.471166
```

_Notice:_ Since the map data of constituencies and counties are inaccurately overlapping a part of _Brandenburg_ constituencies intersect with the county _Berlin_. The sum of all **"quota"** from _Brandenburg_ constituencies in _Berlin_ county is 0.03708, which means 3.7% of _Berlin_s area will be influenced by voting results descending from constituency of _Brandenburg_.