**Election Results**  
Constituency 1<->n ElectionResult n<->1 Party  
ElectionResult(Constituency_ID, Party_ID, Votes)  
```
CREATE TABLE public.electionResult (
	constituencyId INTEGER NOT NULL,
	partyId INTEGER NOT NULL,
	votes INTEGER,
	PRIMARY KEY(constituencyId, partyId)
)
```
Party(Party_ID, Name)  
```
CREATE TABLE public.party (
	partyId SERIAL NOT NULL,
	name CHARACTER(200),
	PRIMARY KEY(partyId)
)
```
**Constituency Data**  
Constituency 1<->n ConstituencyData  
ConstituencyData(Constituency_ID, Key(string), Value(string/int/etc))  

**County Data**  
County 1 <-> n CountyData  
CountyData(County_ID, Key(string), Value(string/int/etc))  

**County**  
County(County_ID, Name, Nr, coordinates)  

**Constituency**  
Constituency(Constituency_ID, Name, Nr, coordinates)  