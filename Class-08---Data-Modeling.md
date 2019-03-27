[Resource](https://www.youtube.com/watch?v=ZS_kXvOeQ5Y) - Awesome video comparing sql vs nosql databases

[Resource](https://www.thegeekstuff.com/2014/01/sql-vs-nosql-db/?utm_source=tuicool)

[Resource](https://highlyscalable.wordpress.com/2012/03/01/nosql-data-modeling-techniques/)

# SQL Databases
* primarily called relational databases
* table based databases
* have predefined schemas that dictate the shape the data must be in in order to access the database
* vertically scalable (to get more space you have to add space to a single server)
* not horizontally scalable (data cannot be split across multiple servers)
* use structured query language to define and manipulate data and is the same across SQL servers
* Examples: MySql, Oracle, Sqlite, Postgres and MS-SQL. NoSQL 
* Good fit when you need to make a lot of complex queries
* Not a good fit for hierarchical data storage

# NoSQL Databases
* non-relational or distributed databases
* collections of information that can be stored in a variety of different ways (key-value pair, documents, graph databases or wide-column stores) 
* data tends to be unstructured with dynamic schema
* horizontally scalable
* use unstructured query language to access and manipulate data which varies between servers
* Examples: MongoDB, BigTable, Redis, RavenDb, Cassandra, Hbase, Neo4j and CouchDb
* Due to unstructured query language... not a good fit when you need to make a lot of complex queries
* Good fit for hierarchical data storage because the data can be accessed using a key-value pair way of storing data (like JSON)

![SQL vs NoSQL Screenshot](https://drive.google.com/file/d/1Y_AmRaNd6yTeoOgaFzYKrkxZgINPCN5X/view?usp=sharing)