[**Election Results**](http://www.bundeswahlleiter.de/de/bundestagswahlen/BTW_BUND_13/veroeffentlichungen/ergebnisse/kerg.csv) 
extracted by the parser found [here](https://github.com/a-d/spatial.election/blob/master/spatial.election.parsers/parser/parsers/ElectionResultParser.java), resulting in data found [here](https://github.com/a-d/spatial.election/blob/master/spatial.election.data/electionResultObjects.csv)  
```
COPY public.electionresult FROM path_to_file WITH csv DELIMITER ',' QUOTE '"'
```

**Parties**  
extracted from the election results and copied to a separate .csv file [here](https://github.com/a-d/spatial.election/blob/master/spatial.election.data/parties.csv)
```
COPY public.party FROM path_to_file WITH DELIMITER ','
```  

**Shape Files**
* [constituencies](http://www.bundeswahlleiter.de/de/bundestagswahlen/BTW_BUND_13/wahlkreiseinteilung/wahlkreisgeometrie/Geometrie_Wahlkreise_18DBT_VG1000_ETRS89.zip)
* [German administrative borders](http://www.gadm.org/)  

[Structural Data](http://www.bundeswahlleiter.de/de/bundestagswahlen/BTW_BUND_13/strukturdaten/StruktBtwkr2013.csv)