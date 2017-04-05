This project intends to list and document all possible data modelling techniques in all popular kind of data store mechanism whether its traditional RDBMS or the recent popular NO Sql Stores or the Big Data Landscape(Hadoop). 

We hope to cover commonly used Text data formats like, Delimited Files, XML, JSON as well as the most popular Binary File formats like Avro, Parquet, ORC and Sequence Files as the data storage formats to store data for the data modelling scenarios.

We intend to cover not only the standard transactional data but also the Temporal data and Hierarchical data as well as the BI/Reporting data/OLAP data model.

While modelling data, we also want to cater for the data load scenarios like Snapshot load as well as the CDC(Change Data Capture).

## Use cases for NoSql databases
|Use Case Scenario|Use Case Requirements|Recommended Database
| ------------- |:-------------:| -----:|
|	Complex transactions	|	Can’t afford to lose data Example – Inventory management system that needs to be fully ACID compliant	|	Relational or Grid database	|
|	Highly scalable	|	Scale-out partitioning, live addition and removal of nodes, load balancing, automatic sharding and rebalancing and fault tolerance	|	No SQL and RDBMS	|
|	Always be able to write	|	High availability and eventual consistency	|	Bigtable clones	|
|	Small and continuous reads and writes	|	Data may be volatile but needs fast streaming type of processing and in-memory accessing	|	Document or Key-value type of No SQL databases	|
|	Social network operations	|	Discover networks, relationships, pattern matching and correlations	|	Graph databases, Riak, Redis	|
|	Wide variety of access patterns across many different data types	|	Breadth search and depth search, patterns findings, long running queries, deep analytic type of usage	|	Document databases	|
|	Offline reporting with large data sets	|	Mostly for data exploratory analysis purpose	|	Hadoop/MapReduce	|
|	Distributed data management	|	Spanning multiple data centers to handle latency and are partition tolerant	|	Bigtable Clones	|
|	CRUD applications	|	Access complex data without joins	|	Document databases	|
|	Search applications	|	Content Analytics	|	Riak	|
|	Operations on multiple data structures	|	Lists, Sets, Queues, Publish-Subscribe	|	Redis	|
|	Programmer friendliness	|	Rapid Application development and deployment	|	Document databases and Key-value databases	|
|	Transactions oriented with real-time processing	|	Data roll-ups, time windowing, materialized views, real time data feeds	|	Volt DB	|
|	Log processing	|	Continuous streams of data that may have no consistency	|	Bigtable clones	|
|	Dynamic relationship building	|	Dynamically build relationships between object that have dynamic properties; will not require a rigid schema and models needs to be developed programmatically	|	Graph databases	|
|	Large Media – BLOB types	|	Support large media data types, Caching of web pages or to save complex objects that were expensive to join in a relational database, etc.	|	S3, Mongo DB	|
|	Bulk upload	|	Bulk upload lots of data quickly and efficiently	|	Mostly RDBMS solutions	|
|	Easier upgrade options	|	Fluid schema system that supports optional fields, adding fields, deleting fields without requiring to build an entire schema migration framework	|	Document databases or Key-value databases	|
|	Mobile platform	|	For multichannel data ingestion as well as data consumption	|	Couch DB, Mobile Couchbase	|

