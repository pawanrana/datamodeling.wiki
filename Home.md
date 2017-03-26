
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
### XML in Hive
To perform this recipe, you should have a running Hadoop cluster as well as the latest version of Hive installed on it. Here, I am using Hive 1.2.1. Apart from Hive, we also need XML SerDe.

There are various XML SerDe that have been made available by open source developers. Out of these, XML SerDe at https://github.com/dvasilen/Hive-XML-SerDe is well developed and quite useful. So, we can download the jar from http://search.maven.org/remotecontent?filepath=com/ibm/spss/hive/serde2/xml/hivexmlserde/1.0.5.3/hivexmlserde-1.0.5.3.jar.

How to do it...
Now, let's assume that in our e-commerce project, we have data that is stored in the XML format, as follows:
```
<products>
    <product id="1">
        <name>iPhone 6</name>
        <category>phone</category>
        <price>600</price>
        <stock>14</stock>
        <features>
            <storage>64GB</storage>
            <battery>20Hrs</battery>
        </features>
    </product>
    <product id="2">
        <name>iPhone 6 Plus</name>
        <category>phone</category>
        <price>800</price>
        <stock>15</stock>
        <features>
            <storage>64GB</storage>
            <battery>10Hrs</battery>
        </features>
    </product>
    <product id="3">
        <name>Samsung S6</name>
        <category>phone</category>
        <price>650</price>
        <stock>12</stock>
        <features>
            <storage>16GB</storage>
            <battery>10Hrs</battery>
        </features>
    </product>
</products>
```
We will be using the XML SerDe to analyze this data. First of all, we need to start a Hive prompt and add the downloaded jar:
```
hive> ADD JAR hivexmlserde-1.0.5.3.jar;
Added [hivexmlserde-1.0.5.3.jar] to class path
Added resources: [hivexmlserde-1.0.5.3.jar]
```
Next, we'll write create a table statement, as shown here:
```
CREATE TABLE product_xml(
id STRING, 
name STRING, 
category STRING,
price DOUBLE,
stock BIGINT,
features map<string,string>)
ROW FORMAT SERDE 'com.ibm.spss.hive.serde2.xml.XmlSerDe'
WITH SERDEPROPERTIES (
"column.xpath.id"="/product/@id",
"column.xpath.name"="/product/name/text()",
"column.xpath.category"="/product/category/text()",
"column.xpath.price"="/product/price/text()",
"column.xpath.stock"="/product/stock/text()",
"column.xpath.features"="/product/features/*"
)
STORED AS
INPUTFORMAT 'com.ibm.spss.hive.serde2.xml.XmlInputFormat'
OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.IgnoreKeyTextOutputFormat'
TBLPROPERTIES (
"xmlinput.start"="<product id",
"xmlinput.end"="</product>"
);
```
Now that the table is created, we can load the data into this table and execute the select query to check whether the data is loaded properly:
```
LOAD DATA LOCAL INPATH 'products.xml' INTO TABLE product_xml;
hive> select * from product_xml;
OK
1	iPhone 6	phone	600.0	14	{"battery":"20Hrs","storage":"64GB"}
2	iPhone 6 Plus	phone	800.0	15	{"battery":"10Hrs","storage":"64GB"}
3	Samsung S6	phone	650.0	12 {"battery":"10Hrs","storage":"16GB"}
Time taken: 0.071 seconds, Fetched: 3 row(s)
```
We can execute various queries, such as other Hive queries, and the XML SerDe will automatically take care of serialization and deserialization:
```
hive> select * from product_xml
>where price > 620;
OK
2	iPhone 6 Plus	phone	800.0	15	{"battery":"10Hrs","storage":"64GB"}
3	Samsung S6	phone	650.0	12	{"battery":"10Hrs","storage":"16GB"}
Time taken: 0.123 seconds, Fetched: 2 row(s)
```
Also, please go through the link below to get more understanding of xml handling in hive.
https://github.com/pawanrana/Hive-XML-SerDe
http://stackoverflow.com/questions/24607685/loading-xml-data-into-hive-table-org-apache-hadoop-hive-ql-metadata-hiveexcepti

Schema-On-Read Approach for Xml Handling in Hive - http://completehadooptraining.blogspot.in/2013/02/hivexml-processing.html

Infer XML Schema from XML - https://github.com/pawanrana/spark-xml

### Json in Hive

https://pkghosh.wordpress.com/2012/05/06/hive-plays-well-with-json/
https://github.com/apache/hcatalog/blob/branch-0.5/core/src/main/java/org/apache/hcatalog/data/JsonSerDe.java
http://ottomata.org/tech/too-many-hive-json-serdes/

Infer Json Schema from a Json file - https://github.com/pawanrana/hive-serde-schema-gen
https://github.com/pawanrana/hive-json-schema

Schema on Read (Spark SQL) Approach to parse Json data - https://community.hortonworks.com/articles/43701/json-to-sql-using-spark.html

Schmea on Read (Hive) Approach to parse Json data - https://community.hortonworks.com/articles/37937/importing-and-querying-json-data-in-hive.html

Both Schema-On-Read/Schema-On-Write - http://thornydev.blogspot.in/2013/07/querying-json-records-via-hive.html
```
This SerDe can be used to read data in JSON format. For example, if your JSON files had the following contents: {"field1":"data1","field2":100,"field3":"more data1","field4":123.001} {"field1":"data2","field2":200,"field3":"more data2","field4":123.002} {"field1":"data3","field2":300,"field3":"more data3","field4":123.003} {"field1":"data4","field2":400,"field3":"more data4","field4":123.004}

The following steps can be used to read this data:

Build this project using ant clean build
Copy hive-json-serde.jar to the Hive server
Inside the Hive client, run ADD JAR /path-to/hive-json-serde.jar;
Create a table that uses files where each line is JSON object CREATE EXTERNAL TABLE IF NOT EXISTS my_table ( field1 string, field2 int, field3 string, field4 double ) ROW FORMAT SERDE 'org.apache.hcatalog.data.JsonSerDe' LOCATION '/path-to/my_table/';
Copy your JSON files to /path-to/my_table/. You can now select data using normal SELECT statements SELECT * FROM my_table LIMIT 10;
The table does not have to have the same columns as the JSON files, and vice-versa. If the table has a column that does not exist in the JSON object, it will have a NULL value. If the JSON file contains fields that are not columns in the table, they will be ignored and not visible to the table.

Please remember that columns names in Hive are case-insensitive, so a JSON object with two field names "field1" and "FiElD1" will match the same column.
```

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
## SQL
https://www.slideshare.net/billkarwin/models-for-hierarchical-data
https://www.slideshare.net/quipo/trees-in-the-database-advanced-data-structures/
# Mutable data handling(CDC)

# Facts/Dimensional Modelling