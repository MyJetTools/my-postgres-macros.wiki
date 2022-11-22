## Where Model Use cases

Single Model generates AND bounded where the condition

### Plain simple Fields

```rust
#[derive(WhereInputData)]
pub struct GetInputParam {
    pub client_id: String,
    pub key: String,
}
```
Generates into

```SQL
WHERE client_id = $1 AND key = $2
```

### Operators
Supported operators
* "=" - Equal;
* "!=" or "<>" - Not equal
* ">"
* "<"
* ">="
* "<="


```rust
#[derive(WhereInputData)]
pub struct GetInputParam {
    #[operator(">")]
    pub from_amount: i64,
    #[operator("<")]
    pub to_amount: i64,
}
```
Generates into

```SQL
WHERE from_amount > $1 AND key = $2
```