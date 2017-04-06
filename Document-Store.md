## Relation database logical model
![https://github.com/pawanrana/datamodeling/blob/master/Product-Logical-Model.jpg](https://github.com/pawanrana/datamodeling/blob/master/Product-Logical-Model.jpg)

## Document Store database logical model

Examples: CouchDB, MongoDB

Typical usages: Web applications.

Mostly applicable when the data is in document format; highly unstructured in nature, these documents are stored and retrieved following the XML, JSON, or BSON architecture principles.

By following this approach our product data model will look like below:

Product Id = “001”,ProductName=”Kelogg Cereal”,

Category=[{Category Id:"NT1",CategoryDesc:"Cereal"}],Packaging=[{Packaging ID="BX1", Packaging Desc:”Box-24 inches-Rectangular”}]

## Model Data in CouchBase/MongoDb (Document-Store)	

	- Plain-Text (CSV, TSV, Fixed-Width)

	- Complex Text (complex text structures, array, map, struct)  like Log files, time-series data

	- XML

	- Json

	- Avro

	- Parquet

	- Custom
	
