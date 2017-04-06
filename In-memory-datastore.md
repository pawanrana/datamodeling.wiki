## In-Memory datastore/key-value datastore
Examples: Membase, Redis

Typical usages: Distributed hash table, caching

Key-Value store behaves like hash tables where the values are mapped to keys. The simplicity of this model allows storage and processing of any type of information, thus creating a schema-less storage. Whenever the business application needs excessive read operations or search type of interactions with data, this model is recommended

## Model Data in Redis/DynamoDb (In-Memory, Key-value/Tuple Store)	

	- Plain-Text (CSV, TSV, Fixed-Width)

	- Complex Text (complex text structures, array, map, struct)  like Log files, time-series data

	- XML

	- Json

	- Avro

	- Parquet

	- Custom