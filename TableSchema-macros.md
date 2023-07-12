This attribute enables to auto-create and auto-update table schema.

The cases which are handled are listed here:

* If the table does not exist at all - it's being created according to schema;
* If the column double exists - the column is being created;
* If Primary Key does not exit - it's being created;
* If Index does not exit - it's being created;
* If Primary Key is different between DB and Model - it's being dropped and recreated;
* If Index is different between DB and model - it's being dropped and recreated;
* If the Column property is **can not be NULL**, it can be changed to **can be NULL**;


What can not be done automatically and can be considered as an improvement in the future;

* If the property type is different than a **column type** - it can not be changed since it can have data inside;
* If the property **can be NULL** - and we want to change it to - **can not be NULL** - it can not be changed since it can have null data inside the table already;


## #[primary_key]
Example of the table schema with the primary key, which includes two fields:

```rust
#[derive(SelectDbEntity, InsertDbEntity, UpdateDbEntity)]
pub struct KeyValueDto {
    #[primary_key] //First Primary key field
    pub client_id: String,
    #[primary_key] //Second Primary Key field
    pub key: String,
    pub value: String,
}

```

The same example can be written another way by adding the primary key column order.

```rust
#[derive(SelectDbEntity, InsertDbEntity, UpdateDbEntity)]
pub struct KeyValueDto {
    #[primary_key(1)] //Second Primary Key field
    pub key: String,
    #[primary_key(0)] //First Primary key field
    pub client_id: String,
    pub value: String,
}

```

> The index of the primary key can be 0,1,2 or 1,2,3, or 10,20,30. It helps the table schema engine to understand which field goes first, which one goes second etc.

## #[index]

ToBe Written


## Other field Attributes used by the macros TableSchema

* db_field_name
* sql_type

Same usage as here: https://github.com/MyJetTools/my-postgres-macros/wiki/Other-attributes


