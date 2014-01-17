**Election Results**  
Constituency 1<->n ElectionResult n<->1 Party  
ElectionResult(Constituency_ID, Party_ID, Votes)  
Party(Party_ID, Name)  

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