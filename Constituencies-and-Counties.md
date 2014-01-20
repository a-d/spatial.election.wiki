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


## 4. Derivation of _County_ <-**"Ratio"**-> _Constituency_

Once the constituency meta information about the population is added, you can fully use the county<->constituency dependency relation. Take Berlin for example:

 1) `select * from county_intersecting_constituency where county_label like '%Berlin%' order by area_intersection;`

 This request results in a join of intersecting counties and constituencies, with information about the area of the participate county, constituency and of course the intersection.

```
county_id |	constituency_id	 |	county_label |	constituency_label		 |	area_intersection  |	area_constituency  |	area_county
----------+----------------------+-------------------+-----------------------------------+-------------------------+-----------------------+--------------------
141	  |	58    		 |	"Berlin"     |	"Oberhavel  Havelland II"	 |	  2803665.490080   |	2472931758.37186   |	885316816.471166
141	  |	63    		 |	"Berlin"     |	"Frankfurt (Oder)  Oder-[...]"   |	  5752379.328977   |	2405885789.94363   |	885316816.471166
141	  |	61    		 |	"Berlin"     |	"Potsdam  Potsdam-Mittel[...]"   |	  6948676.937887   |	 727030312.23901   |	885316816.471166
141	  |	62    		 |	"Berlin"     |	"Dahme-Spreewald  Teltow[...]"   |	  8343997.350849   |	3973353611.91130   |	885316816.471166
141	  |	59    		 |	"Berlin"     |	"Märkisch-Oderland  Barn[...]"   |	  8982614.974483   |	2864879802.60181   |	885316816.471166
141	  |	83    		 |	"Berlin"     |	"Berlin-Friedrichshain-K[...]"   |	 28018823.320075   |	  28018823.32007   |	885316816.471166
141	  |	75    		 |	"Berlin"     |	"Berlin-Mitte"			 |	 45474155.779447   |	  45474155.77944   |	885316816.471166
141	  |	82    		 |	"Berlin"     |	"Berlin-Neukölln"	   	 |	 50038162.639312   |	  51552590.88985   |	885316816.471166
141	  |	81    		 |	"Berlin"     |	"Berlin-Tempelhof-Schöne[...]"   |	 50911846.188703   |	  52138379.69080   |	885316816.471166
141	  |	86    		 |	"Berlin"     |	"Berlin-Lichtenberg"		 |	 54387933.428961   |	  54578186.82576   |	885316816.471166
141	  |	85    		 |	"Berlin"     |	"Berlin-Marzahn-Hellersd[...]"   |	 55587278.018553   |	  56213685.87850   |	885316816.471166
141	  |	80   		 |	"Berlin"     |	"Berlin-Charlottenburg-W[...]"   |	 64557831.259508   |	  64557831.25950   |	885316816.471166
141	  |	78   		 |	"Berlin"     |	"Berlin-Spandau  Charlot[...]"   |	 70910610.225396   |	  83642855.89283   |	885316816.471166
141	  |	77    		 |	"Berlin"     |	"Berlin-Reinickendorf"		 |	 77263528.269943   |	  84103703.05926   |	885316816.471166
141	  |	76    		 |	"Berlin"     |	"Berlin-Pankow"			 |	 90999372.170865   |	  95504666.59105   |	885316816.471166
141	  |	79    		 |	"Berlin"     |	"Berlin-Steglitz-Zehlend[...]"   |	102307387.695839   |	 106561169.57164   |	885316816.471166
141	  |	84    		 |	"Berlin"     |	"Berlin-Treptow-Köpenick"	 |	162026255.436742   |	 167319473.44736   |	885316816.471166
```

 2) `select * from county_depending_constituency where county_label like '%Berlin%' order by ratio;`

 This request results in an aggregation of the previous query plus the meta information "population" for the intersecting area. This way a normalized **"ratio"** index is calculated, which defines the areal and residential influence of a constituency to a county. The sum of all constituency "ratio" of a county is 1.

```
county_id |	constituency_id	 |	county_label |	constituency_label		 |	area_intersection  |	density		   |	ratio (pop+area)
----------+----------------------+-------------------+-----------------------------------+-------------------------+-----------------------+--------------------
141	  |	58   		 |	"Berlin"     |	"Oberhavel  Havelland II"	 |	  2803665.490080   |	0.00012369932933   |	0.00010138754615
141	  |	63   		 |	"Berlin"     |	"Frankfurt (Oder)  Oder-[...]"   |	  5752379.328977   |	0.00010046195917   |	0.00016894301149
141	  |	62   		 |	"Berlin"     |	"Dahme-Spreewald  Teltow[...]"   |	  8343997.350849   |	0.00007281003108   |	0.00017760551408
141	  |	59   		 |	"Berlin"     |	"Märkisch-Oderland  Barn[...]"   |	  8982614.974483   |	0.00010489096252   |	0.00027544311838
141	  |	61   		 |	"Berlin"     |	"Potsdam  Potsdam-Mittel[...]"   |	  6948676.937887   |	0.00041937728711   |	0.00085191859494
141	  |	78   		 |	"Berlin"     |	"Berlin-Spandau  Charlot[...]"   |	 70910610.225396   |	0.00316345008997   |	0.06557877211846
141	  |	77   		 |	"Berlin"     |	"Berlin-Reinickendorf"		 |	 77263528.269943   |	0.00293328344681   |	0.06625514961337
141	  |	84   		 |	"Berlin"     |	"Berlin-Treptow-Köpenick"	 |	162026255.436742   |	0.00147382725345   |	0.06981086984696
141	  |	85   		 |	"Berlin"     |	"Berlin-Marzahn-Hellersd[...]"   |	 55587278.018553   |	0.00453804079937   |	0.07374538976875
141	  |	86   		 |	"Berlin"     |	"Berlin-Lichtenberg"		 |	 54387933.428961   |	0.00489939324759   |	0.07789972556760
141	  |	79   		 |	"Berlin"     |	"Berlin-Steglitz-Zehlend[...]"   |	102307387.695839   |	0.00281059227487   |	0.08406126378011
141	  |	80   		 |	"Berlin"     |	"Berlin-Charlottenburg-W[...]"   |	 64557831.259508   |	0.00453701734221   |	0.08562694366875
141	  |	76   		 |	"Berlin"     |	"Berlin-Pankow"			 |	 90999372.170865   |	0.00324486761811   |	0.08632298519291
141	  |	82   		 |	"Berlin"     |	"Berlin-Neukölln"		 |	 50038162.639312   |	0.00624216929635   |	0.09131202384851
141	  |	81   		 |	"Berlin"     |	"Berlin-Tempelhof-Schöne[...]"   |	 50911846.188703   |	0.00643288115183   |	0.09574485479501
141	  |	75   		 |	"Berlin"     |	"Berlin-Mitte"			 |	 45474155.779447   |	0.00756473636736   |	0.10056561496090
141	  |	83   		 |	"Berlin"     |	"Berlin-Friedrichshain-K[...]"   |	 28018823.320075   |	0.01239166955848   |	0.10150110905356
```

_Notice:_ Since the map data of constituencies and counties are inaccurately overlapping a part of _Brandenburg_ constituencies intersect with the county _Berlin_. The sum of all **"ratio"** from _Brandenburg_ constituencies in _Berlin_ county is 0.00158, which means 1.6% of _Berlin_s determined voting results will be descending from _Brandenburg_.