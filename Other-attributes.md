### #[ignore]


Ignores field from SQL rendering

```RUST
#[derive(SelectDbEntity)]
pub struct WhereDto {

 #[ignore]
 pub dt_from: Option<DateTimeAsMicroseconds>,

}
```

### #[ignore_if_null]


Ignores field from SQL rendering if the value of the field is none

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
```

### #[sql]

When the SQL renderer renders select columns, one of the columns can be replaced by whatever is set into #[sql] attribute

```RUST
#[derive(SelectDbEntity)]
pub struct StatisticsDto {
    #[sql("count(*)::int")]
    pub count: i32,
    #[group_by]
    pub asset_id: String,
}
```

### #[db_field_name]

If the column name is different from the struct name - db_field_name can be used to map them

```RUST

#[derive(WhereInputData)]
pub struct WhereDto<'s> {

    #[db_field_name(name = "dt")]
    pub dt_to: Option<DateTimeAsMicroseconds>,

}
```



