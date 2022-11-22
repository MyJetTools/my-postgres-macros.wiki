## Where Model Use cases

Single Model generates AND bounded where condition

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