# Create Order (UNCHANGED)

```mermaid
sequenceDiagram
    actor User
    User->>Order Service: POST /create/<user_id>
    Order Service->>Order Service: Generate UUID for order (key)
    Order Service->>Order Service: Encode order value (msgpack)
    Order Service->>Order Service: Save order to DB (db.set)
    alt Redis error
        Order Service->>User: 400 DB_ERROR_STR
    else
        Order Service->>User: 200 {'order_id': key}
    end
```

# Find Order (UNCHANGED)

```mermaid
sequenceDiagram
    actor User
    User->>Order Service: GET /find/<order_id>
    Order Service->>Order Service: get_order_from_db(order_id)
    Order Service->>Order Service: db.get(order_id)
    alt Redis error
        Order Service->>User: 400 DB_ERROR_STR
    else
        Order Service->>Order Service: msgpack.decode(entry)
        alt Entry is None
            Order Service->>User: 400 Order not found
        else
            Order Service->>Order Service: return order_entry
            Order Service->>User: 200 {order_id, paid, items, user_id, total_cost}
        end
    end
```

# Add Item

* Although `add_item` does not form a 2PL/SAGA transaction, because we are making a request to another service, this means this function is synchronous.
* Thus, we use RabbitMQ to make it asynchronous.

```mermaid

```
