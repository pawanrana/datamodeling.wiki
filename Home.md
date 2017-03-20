# Hadoop Data Types
![Hadoop Data Types](https://github.com/pawanrana/datamodeling/blob/master/hadoop-data-type-writable-interface.png)

# Hadoop - Create Custom DataType
[http://www.snnmo.com/blog/articles/big-data/creating-custom-hadoop-writable-data-type.shtml](http://www.snnmo.com/blog/articles/big-data/creating-custom-hadoop-writable-data-type.shtml)
[https://learnhadoopwithme.wordpress.com/tag/writablecomparable/](https://learnhadoopwithme.wordpress.com/tag/writablecomparable/)
[https://developer.yahoo.com/hadoop/tutorial/module5.html#types](https://developer.yahoo.com/hadoop/tutorial/module5.html#types)
# Hadoop Data Formats
![Hadoop Data Formats](https://github.com/pawanrana/datamodeling/blob/master/hadoop-data-type-inputformat-interface.png)
[https://developer.yahoo.com/hadoop/tutorial/module5.html#inputformat](https://developer.yahoo.com/hadoop/tutorial/module5.html#inputformat)
## Hadoop Input Formats
    Hadoop input formats is made of two principal components
        1. Logical Splits and Not Physical Splits
        2. Record Readers to read records from individual split
    Each splitted chunk is sent to individual Mappers for processing. However, Splits form the rough boundary of the data to be processed by an individual Mapper. The FileInputFormat (and it’s subclasses) generate splits on overall file size.
    Of course, it’s unlikely that all individual Records (a Key and Value that are passed to each Map invocation) lie neatly within these splits: records will often cross splits. The RecordReader, therefore, must handle this, on whom, lies the responsibilty to respect record-boundaries and present a record-oriented view of the logical InputSplit to the individual task.
    In short, a RecordReader could scan from the start of a split for the start of it’s record. It may then continue to read past the end of it’s split to find the end. The InputSplit only contains details about the offsets from the underlying file: data is still accessed through the streams.

# Processing XML in Hadoop
For anyone trying to process XML with Hadoop: try Mahout’s XmlInputFormat.
[http://www.snnmo.com/blog/articles/big-data/Xml-Processing-in-hadoop.shtml](http://www.snnmo.com/blog/articles/big-data/Xml-Processing-in-hadoop.shtml)

# Processing XML in Hadoop - Model in HBase
[http://www.snnmo.com/blog/articles/big-data/XML-parsing-with-Mapreduce.shtml](http://www.snnmo.com/blog/articles/big-data/XML-parsing-with-Mapreduce.shtml)
# Serializer in Hadoop
org.apache.hadoop.io.serializer.WritableSerialization

#Custom Serde and/or Custom Input/Output Data Formats
What is a SerDe? 

1.SerDe is a short name for "Serializer and Deserializer." 

2.Hive uses SerDe and SerDe uses FileFormat to read and write table rows. 

3.HDFS files --> InputFileFormat --> Deserializer --> Row object 

4.Row object --> Serializer --> OutputFileFormat --> HDFS files

You need to have custom fileformat(input/output) when you want to read a record in a different way than usual(where records are separated by '\n'). However, once you have read individual records using Fileformat (by splitting the file in fileformat and customizing the RecordReader) then you need to have customize SerDe if you want to interpret the read records in a custom way.

Let's take an example of JSON format for better understanding.

Scenario 1: Let's say you have an input json file where one line contains one json record. So Default FileInputFormat will work all right as 1 line will be 1 record. So,now you just need Custom Serde to interpret the read record in a way you want.

Scenario 2: If you have an input file where your one json record spans across multiple lines and you want to read it as it is then you should first write a custom input format to read in 1 json record and then this read json record will go to Custom SerDe for Interpretation the way you want to interpret it.

In short, InputFormat reads files and identifies individual records, while DeSerializer converts the bytes returned in one single record to an Object. Similarly, Serializer converts one object into bytes that constitutes a record and Output format writes all the records to a persistance store like File.

#Using SerDe in Hive
[http://blog.cloudera.com/blog/2012/12/how-to-use-a-serde-in-apache-hive/](http://blog.cloudera.com/blog/2012/12/how-to-use-a-serde-in-apache-hive/)
# WIP
## Hadoop File Formats

	- Plain-Text (CSV, TSV, Fixed-Width)

	- Complex Text (complex text structures, array, map, struct) like Log files, time-series data

	- KeyValue

	- SequenceFiles

### 	- Avro
[Avro For RPC](https://github.com/phunt/avro-rpc-quickstart)

[Avro For Data Serialization](https://github.com/pawanrana/avro)

	- Parquet

	- Custom File Formats

## Model Data in Hive
	
### Plain-Text (CSV, TSV, Fixed-Width)

### Complex Text (complex text structures, array, map, struct) like Log files
https://joshuafennessy.com/2015/07/09/introduction-to-hive-complex-data-types-part-1-array/
https://www.cloudera.com/documentation/enterprise/5-5-x/topics/impala_struct.html#struct
 
```
CREATE TABLE user (
     name      STRING,
     id        BIGINT,
     isFTE     BOOLEAN,
     role      VARCHAR(64),
     salary    DECIMAL(8,2),
     phones    ARRAY<INT>,
     deductions MAP<CHAR, FLOAT>,
     address   STRUCT<street:STRING, city:STRING, state:STRING, zip:INT>,
     others    UNIONTYPE<FLOAT,BOOLEAN,STRING>,
     misc      BINARY
     )
ROW FORMAT DELIMITED 
    FIELDS TERMINATED BY '\001'
    COLLECTION ITEMS TERMINATED BY '\002'
    MAP KEYS TERMINATED BY '\003'
    LINES TERMINATED BY '\n';

```
```
There are three complex types in hive,

arrays: It is an ordered collection of elements.The elements in the array must be of the same type.

map: It is an unordered collection of key-value pairs.Keys must be of primitive types.Values can be of any type.

struct: It is a collection of elements of different types.

Examples: complex datatypes

ARRAY:

$ cat >arrayfile
1,abc,40000,a$b$c,hyd
2,def,3000,d$f,bang

hive> create table tab7(id int,name string,sal bigint,sub array<string>,city string)
    > row format delimited   
    > fields terminated by ','
    > collection items terminated by '$';

hive>select sub[2] from tab7 where id=1;

hive>select sub[0] from tab7;

MAP:

$ cat >mapfile
1,abc,40000,a$b$c,pf#500$epf#200,hyd
2,def,3000,d$f,pf#500,bang

hive>create table tab10(id int,name string,sal bigint,sub array<string>,dud map<string,int>,city string)
row format delimited 
fields terminated by ','
collection items terminated by '$'
map keys terminated by '#';

hive> load data local inpath '/home/training/mapfile' overwrite into table tab10;

hive>select dud["pf"] from tab10; 

hive>select dud["pf"],dud["epf"] from tab10; 

STRUCT:

cat >mapfile
1,abc,40000,a$b$c,pf#500$epf#200,hyd$ap$500001
2,def,3000,d$f,pf#500,bang$kar$600038

hive> create table tab11(id int,name string,sal bigint,sub array<string>,dud map<string,int>,addr struct<city:string,state:string,pin:bigint>)
    > row format delimited 
    > fields terminated by ','
    > collection items terminated by '$'
    > map keys terminated by '#';

hive> load data local inpath '/home/training/structfile' into table tab11;

hive>select addr.city from tab11;
```
### XML

### Json

### Avro

### Parquet

### Custom

## Model Data in Hbase/Cassandra	(Wide-Column Store/Column Family)

	- Plain-Text (CSV, TSV, Fixed-Width)

	- Complex Text (complex text structures, array, map, struct)  like Log files, time-series data

	- XML

	- Json

	- Avro

	- Parquet

	- Custom
	
## Model Data in CouchBase/MongoDb (Document-Store)	

	- Plain-Text (CSV, TSV, Fixed-Width)

	- Complex Text (complex text structures, array, map, struct)  like Log files, time-series data

	- XML

	- Json

	- Avro

	- Parquet

	- Custom
	
## Model Data in Redis/DynamoDb (In-Memory, Key-value/Tuple Store)	

	- Plain-Text (CSV, TSV, Fixed-Width)

	- Complex Text (complex text structures, array, map, struct)  like Log files, time-series data

	- XML

	- Json

	- Avro

	- Parquet

	- Custom

## Model Data in GraphStore(Neo4J) 

	- Plain-Text (CSV, TSV, Fixed-Width)

	- Complex Text (complex text structures, array, map, struct)  like Log files, time-series data

	- XML

	- Json

	- Avro

	- Parquet

	- Custom	

## Model Data in Time Series / Streaming Databases - Riak TS 

	- Plain-Text (CSV, TSV, Fixed-Width)

	- Complex Text (complex text structures, array, map, struct)  like Log files, time-series data

	- XML

	- Json

	- Avro

	- Parquet

	- Custom
# Temporal Data Modeling
# Hierarchical Data Modelling
# Mutable data handling(CDC)	
# Facts/Dimensional Modelling