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

### Query Immediate Child

> select * from adjacencylist parent

left join

adjacencylist child

on (child.`Parent Id` = parent.`Record Id`) 

`select * from adjacencylist parent
left join
adjacencylist child
on (child.`Parent Id` = parent.`Record Id`)`

### Query Immediate Parent

select * from adjacencylist child
join
adjacencylist parent
on (child.`Parent Id` = parent.`Record Id`)

## Path Enumeration
## Nested Sets
## Closure Table
https://www.slideshare.net/billkarwin/models-for-hierarchical-data
https://www.slideshare.net/quipo/trees-in-the-database-advanced-data-structures/
# Mutable data handling(CDC)
# Facts/Dimensional Modelling