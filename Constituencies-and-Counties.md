# Table of Contents

1. About Wahlkreise and Landkreise
2. Configuration and Visualization in QGIS Desktop
3. Setup for Postgres (+Postgis)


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
```-- delete old views
DROP MATERIALIZED VIEW IF EXISTS public.county_depending_constituency;
DROP MATERIALIZED VIEW IF EXISTS public.county_intersecting_constituency;

-- create area intersection view
CREATE MATERIALIZED VIEW public.county_intersecting_constituency AS 
 SELECT	lk.id_3 AS county_id,
	wktrns.wkr_nr AS constituency_id,
	CONCAT(lk.name_3, ' (', lk.name_1, ', ', lk.name_2, ')') AS county_label,
	wktrns.wkr_name AS constituency_label,
	ST_AREA(ST_INTERSECTION(ST_SetSRID(lk.geom,4326), wktrns.shape)::geography) AS area_intersection,
	ST_AREA(wktrns.shape::geography) AS area_constituency,
	ST_AREA(ST_SetSRID(lk.geom,4326)::geography) AS area_county
FROM
	county lk
	JOIN (select wkr_nr, wkr_name, ST_Transform(ST_SetSRID(geom,3044), 4326) AS shape FROM constituency) AS wktrns
	ON ST_INTERSECTS(ST_SetSRID(lk.geom,4326), wktrns.shape);

CREATE UNIQUE INDEX county_intersecting_constituency_unique
  ON public.county_intersecting_constituency (county_id, constituency_id);

-- create population and area dependent ratio view
CREATE MATERIALIZED VIEW public.county_depending_constituency AS 
 SELECT	county_id,
	constituency_id,
	county_label,
	constituency_label,
	area_intersection,
	population / area_constituency AS density,
	(population / area_constituency * area_intersection) / ratio_sum AS ratio
FROM
	county_intersecting_constituency
	JOIN constituency ON wkr_nr = constituency_id
	JOIN constituency_meta USING(wkr_nr)
	JOIN (
		SELECT county_id, SUM(population / area_constituency * area_intersection) AS ratio_sum
		FROM county_intersecting_constituency JOIN constituency_meta ON wkr_nr = constituency_id
		GROUP BY county_id
	) aggregated USING(county_id)
;
CREATE UNIQUE INDEX county_depending_constituency_unique
  ON public.county_depending_constituency (county_id, constituency_id);
```