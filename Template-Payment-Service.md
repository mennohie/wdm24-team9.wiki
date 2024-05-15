# Create User

```mermaid
sequenceDiagram
    actor User
    User->>Payment Service: POST /create_user
    Payment Service->>Payment Service: Generate UUID for user (key)
    Payment Service->>Payment Service: Encode user value (msgpack)
    Payment Service->>Payment Service: Save user to DB (db.set)
    alt Redis error
        Payment Service->>User: 400 DB_ERROR_STR
    else
        Payment Service->>User: 200 {'user_id': key}
    end
```

#