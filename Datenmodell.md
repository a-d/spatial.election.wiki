**Election Results**  
Constituency 1<->n ElectionResult n<->1 Party  
ElectionResult(Constituency_ID, Party_ID, election_ID, primaryVotes, secondaryVotes)  
```
CREATE TABLE electionresult
(
  constituencyid integer NOT NULL,
  partyid integer NOT NULL,
  "primaryVotes" integer,
  "secondaryVotes" integer,
  election_electionid bigint,
  CONSTRAINT constituency_fk FOREIGN KEY (constituencyid)
      REFERENCES constituency (gid) MATCH SIMPLE
      ON UPDATE NO ACTION ON DELETE NO ACTION,
  CONSTRAINT election_fk FOREIGN KEY (election_electionid)
      REFERENCES election (electionid) MATCH SIMPLE
      ON UPDATE NO ACTION ON DELETE NO ACTION,
  CONSTRAINT party_fk FOREIGN KEY (partyid)
      REFERENCES party (partyid) MATCH SIMPLE
      ON UPDATE NO ACTION ON DELETE NO ACTION
)
```
Party(Party_ID, Name)  
```
CREATE TABLE public.party 
(
	partyId SERIAL NOT NULL,
	name CHARACTER(200),
	PRIMARY KEY(partyId)
)
```
**Constituency Data**  
Constituency 1<->n ConstituencyData  
ConstituencyData(Constituency_ID, Key(string), Value(string/int/etc))  
```
CREATE TABLE public.constituency_data
(
  gid BIGINT NOT NULL,
  key CHARACTER VARYING(255),
  value BIGINT NOT NULL,
  CONSTRAINT belongs_to_constituency FOREIGN KEY (gid)
      REFERENCES constituency (gid) MATCH SIMPLE
      ON UPDATE NO ACTION ON DELETE NO ACTION
)
```
**County Data**  
County 1 <-> n CountyData  
CountyData(County_ID, Key(string), Value(string/int/etc))  
```
CREATE TABLE public.county_data
(
  gid BIGINT NOT NULL,
  key CHARACTER VARYING(255),
  value BIGINT NOT NULL,
  CONSTRAINT belongs_to_county FOREIGN KEY (gid)
      REFERENCES county (gid) MATCH SIMPLE
      ON UPDATE NO ACTION ON DELETE NO ACTION
)
```
**County**  
County(County_ID, Name, Nr, coordinates)  

**Constituency**  
Constituency(Constituency_ID, Name, Nr, coordinates)  