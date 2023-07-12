This attribute enables to auto-create and auto-update table schema.

The cases which are handled are listed here:

* If the table does not exist at all - it's being created according to schema;
* If the column double exists - the column is being created;
* If Primary Key does not exit - it's being created;
* If Index does not exit - it's being created;
* If Primary Key is different between DB and Model - it's being dropped and recreated;
* If Index is different between DB and model - it's being dropped and recreated;
* If the Column property is 'can be NULL' it can be changed to 'can not be null';




