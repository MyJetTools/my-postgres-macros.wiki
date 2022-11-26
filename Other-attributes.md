### #[Ignore_if_null]


Ignores field from SQL rendering if null

```RUST
#[derive(SelectDbEntity)]
pub struct WhereDto {

 #[ignore_if_null]
 pub dt_from: Option<DateTimeAsMicroseconds>,

}
```


### #[Json]

the text value of the table cell can be deserialized into JSON

```RUST
#[derive(SelectDbEntity)]
pub struct WhereDto {

 #[json]
 pub dt_from: String,

}
```