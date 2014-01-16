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
 * Download: [SHP, LATIN1-Encoding](http://www.bundeswahlleiter.de/de/bundestagswahlen/BTW_BUND_13/wahlkreiseinteilung/wahlkreisgeometrie/Geometrie_Wahlkreise_18DBT_VG1000_ETRS89.zip)
 * Projection: **EPSG:3044 - ETRS89 / ETRS-TM32**
* [Landkreise](http://download.geofabrik.de/europe/germany.html)
 * Download [SHP, LATIN1-Encoding](http://www.arcgis.com/home/item.html?id=ae25571c60d94ce5b7fcbf74e27c00e0)
 * Projection: **EPSG:4326 - WGS84**

### Visualization

![WahlkreiseNLandkreise](http://i.imgur.com/y85CXB4.png)

### Issues

![WahlkreisVLandkreis](http://i.imgur.com/m3YWplu.png)

1. _Wahlkreise_ and _Landkreise_ are not dependent, thus their areas are freely intersecting each other.
2. _Wahlkreise_ and _Landkreise_ show a different degree of accuracy in position and detail when it comes to border polygons.



## 3. Setup for Postgres (+Postgis)

1. Import shapefiles to the database _public_ schema.
 * _Landkreise_ -> "landkreise"; default encoding: UTF-8
 * _Wahlkreise_ -> "wahlkreise"; default encoding: LATIN1

2. Add a table "wahlkreise_meta" to later add important meta information of _Wahlkreise_.
```-- Add tables for meta information
CREATE TABLE public.wahlkreise_meta
(
  wkr_nr smallint NOT NULL,
  population bigint NOT NULL,
  CONSTRAINT prim PRIMARY KEY (wkr_nr)
);
INSERT INTO wahlkreise_meta (SELECT wkr_nr, 1 FROM wahlkreise);
```


3. Add two materialized SQL-Views (virtual tables) for intersections / dependencies between "landkreise" and "wahlkreise":
```-- delete old views
DROP MATERIALIZED VIEW IF EXISTS public.landkreise_depending_wahlkreise;
DROP MATERIALIZED VIEW IF EXISTS public.landkreise_intersecting_wahlkreise;

-- create area intersection view
CREATE MATERIALIZED VIEW public.landkreise_intersecting_wahlkreise AS 
 SELECT	lk.id_3 AS landkreis_id,
	wktrns.wkr_nr AS wahlkreis_id,
	CONCAT(lk.name_3, ' (', lk.name_1, ', ', lk.name_2, ')') AS landkreis_label,
	wktrns.wkr_name AS wahlkreis_label,
	ST_AREA(ST_INTERSECTION(ST_SetSRID(lk.geom,4326), wktrns.shape)::geography) AS area_intersection,
	ST_AREA(wktrns.shape::geography) AS area_wahlkreis,
	ST_AREA(ST_SetSRID(lk.geom,4326)::geography) AS area_landkreis
FROM
	landkreise lk
	JOIN (select wkr_nr, wkr_name, ST_Transform(ST_SetSRID(geom,3044), 4326) AS shape FROM wahlkreise) AS wktrns
	ON ST_INTERSECTS(ST_SetSRID(lk.geom,4326), wktrns.shape)
WHERE lk.name_3 = 'Berlin';

CREATE UNIQUE INDEX landkreise_intersecting_wahlkreise_unique
  ON public.landkreise_intersecting_wahlkreise (landkreis_id, wahlkreis_id);

-- create population and area dependent ratio view
CREATE MATERIALIZED VIEW public.landkreise_depending_wahlkreise AS 
 SELECT	landkreis_id,
	wahlkreis_id,
	landkreis_label,
	wahlkreis_label,
	area_intersection,
	population / area_wahlkreis AS density,
	(population / area_wahlkreis * area_intersection) / ratio_sum AS ratio
FROM
	landkreise_intersecting_wahlkreise
	JOIN wahlkreise ON wkr_nr = wahlkreis_id
	JOIN wahlkreise_meta USING(wkr_nr)
	JOIN (
		SELECT landkreis_id, SUM(population / area_wahlkreis * area_intersection) AS ratio_sum
		FROM landkreise_intersecting_wahlkreise JOIN wahlkreise_meta ON wkr_nr = wahlkreis_id
		GROUP BY landkreis_id
	) aggregated USING(landkreis_id)
;
CREATE UNIQUE INDEX landkreise_depending_wahlkreise_unique
  ON public.landkreise_depending_wahlkreise (landkreis_id, wahlkreis_id);
```