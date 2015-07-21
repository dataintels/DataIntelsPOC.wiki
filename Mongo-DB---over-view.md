Following notes taken while going through https://www.youtube.com/watch?v=liQzIsFnCr0&app=desktop



document oriennted databases

RDBMS
OLAP
NoSQL

Horizontal Scalability

Key Value Store
Memcached, Redis

Tabular
Hbase
BigTable

Document Oriented
ex, MongoDB

what is missing ???

No Joins support, 
No complex transactions support, 
No contraints support

what is extra ?

it has query language

Features

Ad hoc queries/..

indexing is also supported - any fiel

Master-slave replication is also supported..

write on slave is not supported
duplication of data --- runs over multiple servers

The data is duplicated to keep the system up and running in case of hardware failure

Big data - multiple compueters - distributed computeres

protection of hardware failure is built into software

scalable - scales horizontally 

new machines can be added to a running databases

FileStorage - GridFS

MapReduce can be used for batch processing of data aggregate operations

offers similar functionality as SQL Group by clause

MapReduce - divide into smaller computation and sent to small group and after small computeation which gets aggreated to sent to caller

native support for locations in built

Capped collections

2010 - 1.4

2013 - 2.4

No conversation required (records and objects conversation) in mongo DB

Mongo db can be used for 

to store, user accounts, forms data, content management system, geo data, application configurations and log data




