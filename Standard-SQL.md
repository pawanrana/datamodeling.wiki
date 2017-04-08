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
![https://github.com/pawanrana/datamodeling/blob/master/categories.png](https://github.com/pawanrana/datamodeling/blob/master/categories.png)
## Adjacency List
Store Parent Id adjacent to the record Id i.e. Each record knows about it's immediate parent only.

### Adjacency List model

```
CREATE TABLE category(
        category_id INT AUTO_INCREMENT PRIMARY KEY,
        name VARCHAR(20) NOT NULL,
        parent INT DEFAULT NULL
);

INSERT INTO category VALUES(1,'ELECTRONICS',NULL),(2,'TELEVISIONS',1),(3,'TUBE',2),
        (4,'LCD',2),(5,'PLASMA',2),(6,'PORTABLE ELECTRONICS',1),(7,'MP3 PLAYERS',6),(8,'FLASH',7),
        (9,'CD PLAYERS',6),(10,'2 WAY RADIOS',6);

SELECT * FROM category ORDER BY category_id;
+-------------+----------------------+--------+
| category_id | name                 | parent |
+-------------+----------------------+--------+
|           1 | ELECTRONICS          |   NULL |
|           2 | TELEVISIONS          |      1 |
|           3 | TUBE                 |      2 |
|           4 | LCD                  |      2 |
|           5 | PLASMA               |      2 |
|           6 | PORTABLE ELECTRONICS |      1 |
|           7 | MP3 PLAYERS          |      6 |
|           8 | FLASH                |      7 |
|           9 | CD PLAYERS           |      6 |
|          10 | 2 WAY RADIOS         |      6 |
+-------------+----------------------+--------+
10 rows in set (0.00 sec) 
```
### Entire Tree Retrieval

```
SELECT t1.name AS lev1, t2.name as lev2, t3.name as lev3, t4.name as lev4
FROM category AS t1
LEFT JOIN category AS t2 ON t2.parent = t1.category_id
LEFT JOIN category AS t3 ON t3.parent = t2.category_id
LEFT JOIN category AS t4 ON t4.parent = t3.category_id
WHERE t1.name = 'ELECTRONICS';

+-------------+----------------------+--------------+-------+
| lev1        | lev2                 | lev3         | lev4  |
+-------------+----------------------+--------------+-------+
| ELECTRONICS | TELEVISIONS          | TUBE         | NULL  |
| ELECTRONICS | TELEVISIONS          | LCD          | NULL  |
| ELECTRONICS | TELEVISIONS          | PLASMA       | NULL  |
| ELECTRONICS | PORTABLE ELECTRONICS | MP3 PLAYERS  | FLASH |
| ELECTRONICS | PORTABLE ELECTRONICS | CD PLAYERS   | NULL  |
| ELECTRONICS | PORTABLE ELECTRONICS | 2 WAY RADIOS | NULL  |
+-------------+----------------------+--------------+-------+
6 rows in set (0.00 sec)
```
### Finding All Leaf Nodes

```
SELECT t1.name FROM
category AS t1 LEFT JOIN category as t2
ON t1.category_id = t2.parent
WHERE t2.category_id IS NULL;

+--------------+
| name         |
+--------------+
| TUBE         |
| LCD          |
| PLASMA       |
| FLASH        |
| CD PLAYERS   |
| 2 WAY RADIOS |
+--------------+
```

### Retrieval of Full Path

```
SELECT t1.name AS lev1, t2.name as lev2, t3.name as lev3, t4.name as lev4
FROM category AS t1
LEFT JOIN category AS t2 ON t2.parent = t1.category_id
LEFT JOIN category AS t3 ON t3.parent = t2.category_id
LEFT JOIN category AS t4 ON t4.parent = t3.category_id
WHERE t1.name = 'ELECTRONICS' AND t4.name = 'FLASH';

+-------------+----------------------+-------------+-------+
| lev1        | lev2                 | lev3        | lev4  |
+-------------+----------------------+-------------+-------+
| ELECTRONICS | PORTABLE ELECTRONICS | MP3 PLAYERS | FLASH |
+-------------+----------------------+-------------+-------+
1 row in set (0.01 sec)
```

### Limitations of Adjacency List Model

Working with the adjacency list model in pure SQL can be difficult at best. Before being able to see the full path of a category we have to know the level at which it resides. In addition, special care must be taken when deleting nodes because of the potential for orphaning an entire sub-tree in the process (delete the portable electronics category and all of its children are orphaned). Some of these limitations can be addressed through the use of client-side code or stored procedures. With a procedural language we can start at the bottom of the tree and iterate upwards to return the full tree or a single path. We can also use procedural programming to delete nodes without orphaning entire sub-trees by promoting one child element and re-ordering the remaining children to point to the new parent.

### Recursion in SQL

![https://github.com/pawanrana/datamodeling/blob/master/recursion-hierachies.jpg](https://github.com/pawanrana/datamodeling/blob/master/recursion-hierachies.jpg)
## Path Enumeration
## Nested Sets

![https://github.com/pawanrana/datamodeling/blob/master/nested_categories_1.png](https://github.com/pawanrana/datamodeling/blob/master/nested_categories_1.png)

![https://github.com/pawanrana/datamodeling/blob/master/nested_numbered.png](https://github.com/pawanrana/datamodeling/blob/master/nested_numbered.png)

![https://github.com/pawanrana/datamodeling/blob/master/nested_numbered_tree.png](https://github.com/pawanrana/datamodeling/blob/master/nested_numbered_tree.png)
## Closure Table
https://www.slideshare.net/billkarwin/models-for-hierarchical-data
https://www.slideshare.net/quipo/trees-in-the-database-advanced-data-structures/
# Mutable data handling(CDC)
# Facts/Dimensional Modelling