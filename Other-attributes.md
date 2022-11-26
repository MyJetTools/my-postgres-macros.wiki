### #[Ignore_if_null]


Ignores field from SQL rendering if null

```RUST
#[derive(WhereInputData)]
pub struct WhereDto {
 #[ignore_if_null]
 pub dt_from: Option<DateTimeAsMicroseconds>
}
```


### #[Json]

text value of table cell can be deserialized into Json

```RUST
#[derive(WhereInputData)]
pub struct WhereDto {
 #[json]
 pub dt_from: String
}
```