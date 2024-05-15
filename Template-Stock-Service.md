# Create Item

```mermaid
sequenceDiagram
    actor User
    User->>Stock Service: POST /item/create/<price>
    Stock Service->>Stock Service: Generate UUID for item (key)
    Stock Service->>Stock Service: Encode item value (msgpack)
    Stock Service->>Stock Service: Save item to DB (db.set)
    alt Redis error
        Stock Service->>User: 400 DB_ERROR_STR
    else
        Stock Service->>User: 200 {'item_id': key}
    end
```

# Find Item

```mermaid
sequenceDiagram
    actor User
    User->>Stock Service: GET /find/<item_id>
    Stock Service->>Stock Service: get_item_from_db(item_id)
    Stock Service->>Stock Service: db.get(item_id)
    alt Redis error
        Stock Service->>User: 400 DB_ERROR_STR
    else
        Stock Service->>Stock Service: msgpack.decode(entry)
        alt Entry is None
            Stock Service->>User: 400 Item not found
        else
            Stock Service->>Stock Service: return item_entry
        end
    end
    Stock Service->>User: 200 {"stock": item_entry.stock, "price": item_entry.price}
```

# Add Stock

```mermaid
sequenceDiagram
    actor User
    User->>Stock Service: POST /add/<item_id>/<amount>
    Stock Service->>Stock Service: get_item_from_db(item_id)
    Stock Service->>Stock Service: db.get(item_id)
    alt Redis error
        Stock Service->>User: 400 DB_ERROR_STR
    else
        Stock Service->>Stock Service: msgpack.decode(entry)
        alt Entry is None
            Stock Service->>User: 400 Item not found
        else
            Stock Service->>Stock Service: return item_entry
        end
    end

    Stock Service->>Stock Service: Update item stock
    Stock Service->>Stock Service: db.set(item_id, msgpack.encode(item_entry))
    alt Redis error
        Stock Service->>User: 400 DB_ERROR_STR
    else
        Stock Service->>User: 200 Item stock updated
    end
```

# Remove Stock

```mermaid
sequenceDiagram
    actor User
    User->>Stock Service: POST /subtract/<item_id>/<amount>
    Stock Service->>Stock Service: get_item_from_db(item_id)
    Stock Service->>Stock Service: db.get(item_id)
    alt Redis error
        Stock Service->>User: 400 DB_ERROR_STR
    else
        Stock Service->>Stock Service: msgpack.decode(entry)
        alt Entry is None
            Stock Service->>User: 400 Item not found
        else
            Stock Service->>Stock Service: return item_entry
        end
    end

    Stock Service->>Stock Service: Update item stock (subtract amount)
    alt Stock below zero
        Stock Service->>User: 400 Stock cannot be reduced below zero
    else
        Stock Service->>Stock Service: db.set(item_id, msgpack.encode(item_entry))
        alt Redis error
            Stock Service->>User: 400 DB_ERROR_STR
        else
            Stock Service->>User: 200 Item stock updated
        end
    end
```