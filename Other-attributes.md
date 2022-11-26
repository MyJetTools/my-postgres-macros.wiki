### #[ignore_if_null]


Ignores field from SQL rendering if null

```RUST
#[derive(SelectDbEntity)]
pub struct WhereDto {

 #[ignore_if_null]
 pub dt_from: Option<DateTimeAsMicroseconds>,

}
```


### #[json]

the text value of the table cell can be deserialized into JSON

```RUST
#[derive(SelectDbEntity)]
pub struct WhereDto {

 #[json]
 pub dt_from: String,

}
```

### #[order_by] and #[order_by_desc]

Fields that are marked by these attributes - are used to render Order by part of SQL statement.



```RUST
#[derive(SelectDbEntity)]
pub struct WhereDto {

 #[order_by]
 pub dt_from: String,

}