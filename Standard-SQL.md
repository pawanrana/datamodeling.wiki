## Aggregation
https://www.safaribooksonline.com/library/view/joe-celkos-sql/9780128007617/B9780128007617000255.xhtml
https://www.safaribooksonline.com/library/view/joe-celkos-sql/9780128007617/B9780128007617000310.xhtml
## Window Functions
https://community.modeanalytics.com/sql/tutorial/sql-window-functions/
## Pivoting
https://community.modeanalytics.com/sql/tutorial/sql-pivot-table/
## SubQueries
https://community.modeanalytics.com/sql/tutorial/sql-pivot-table/
## Data Cleansing
https://community.modeanalytics.com/sql/tutorial/sql-string-functions-for-cleaning/
# Temporal Data Modeling
# Hierarchical Data Modelling

https://www.safaribooksonline.com/library/view/joe-celkos-sql/9780128007617/B9780128007617000280.xhtml

## Adjacency List
Store Parent Id adjacent to the record Id i.e. Each record knows about it's immediate parent only.

|Record Id|Parent Id|Other Columns
| ------------- |:-------------:| -----:|
|	1	|	NULL	|	Record1	|
|	2	|	1	|	Record2	|
|	3	|	1	|	Record3	|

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

## Path Enumeration
## Nested Sets
## Closure Table
https://www.slideshare.net/billkarwin/models-for-hierarchical-data
https://www.slideshare.net/quipo/trees-in-the-database-advanced-data-structures/
# Mutable data handling(CDC)
# Facts/Dimensional Modelling