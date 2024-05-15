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

# Find User

```mermaid
sequenceDiagram
    actor User
    User->>Payment Service: GET /find_user/<user_id>
    Payment Service->>Payment Service: get_user_from_db(user_id)
    Payment Service->>Payment Service: db.get(user_id)
    alt Redis error
        Payment Service->>User: 400 DB_ERROR_STR
    else
        Payment Service->>Payment Service: msgpack.decode(entry)
        alt Entry is None
            Payment Service->>User: 400 User not found
        else
            Payment Service->>Payment Service: return user_entry
        end
    end

    Payment Service->>User: 200 {"user_id": user_id, "credit": user_entry.credit}
```

# Add Credit

```mermaid
sequenceDiagram
    actor User
    User->>Payment Service: POST /add_funds/<user_id>/<amount>
    Payment Service->>Payment Service: get_user_from_db(user_id)
    Payment Service->>Payment Service: db.get(user_id)
    alt Redis error
        Payment Service->>User: 400 DB_ERROR_STR
    else
        Payment Service->>Payment Service: msgpack.decode(entry)
        alt Entry is None
            Payment Service->>User: 400 User not found
        else
            Payment Service->>Payment Service: return user_entry
        end
    end

    Payment Service->>Payment Service: Update user credit
    Payment Service->>Payment Service: db.set(user_id, msgpack.encode(user_entry))
    alt Redis error
        Payment Service->>User: 400 DB_ERROR_STR
    else
        Payment Service->>User: 200 User credit updated
    end
```

# Remove Credit

```mermaid
sequenceDiagram
    actor User
    User->>Payment Service: POST /pay/<user_id>/<amount>
    Payment Service->>Payment Service: get_user_from_db(user_id)
    Payment Service->>Payment Service: db.get(user_id)
    alt Redis error
        Payment Service->>User: 400 DB_ERROR_STR
    else
        Payment Service->>Payment Service: msgpack.decode(entry)
        alt Entry is None
            Payment Service->>User: 400 User not found
        else
            Payment Service->>Payment Service: return user_entry
        end
    end

    Payment Service->>Payment Service: Update user credit (subtract amount)
    alt Credit below zero
        Payment Service->>User: 400 Credit cannot be reduced below zero
    else
        Payment Service->>Payment Service: db.set(user_id, msgpack.encode(user_entry))
        alt Redis error
            Payment Service->>User: 400 DB_ERROR_STR
        else
            Payment Service->>User: 200 User credit updated
        end
    end
```