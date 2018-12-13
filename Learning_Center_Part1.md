**1. how to filter Cassandra query by a field in user defined type?** 

- SELECT * FROM Instrument WHERE context_id='66902'and data_classification='INSTRUMENTS' and instrument_id = {domain : ",type : ",name : ",value : '91649356'} 

The structure of the above Frozen DDT type column instrument_id looks like below and the Partition Keys consist of column 
	-	context_id (text), 
	-	data_classification (text) and 
	-	instrument_id (frozen<id_typ>) 

{ "domain" : "", "type" • ", "name" : "",1 "value" : "212589640" } 