# Create Order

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

# Find Order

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

```mermaid
sequenceDiagram
    actor User
    User->>Order Service: POST /addItem/<order_id>/<item_id>/<quantity>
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
        end
    end
    Order Service->>Stock Service: GET /stock/find/<item_id>
    Stock Service->>Stock Service: get_item_from_db(item_id)
    Stock Service->>Stock Service: db.get(item_id)
    alt Redis error
        Stock Service->>Order Service: 400 DB_ERROR_STR
        Order Service->>User: 400 DB_ERROR_STR
    else
        Stock Service->>Stock Service: msgpack.decode(entry)
        alt Entry is None
            Stock Service->>Order Service: 400 Item not found
            Order Service->>User: 400 Item not found
        else
            Stock Service->>Order Service: 200 {stock, price}
        end
    end
    Order Service->>Order Service: Append item and update total cost
    Order Service->>Order Service: db.set(order_id, msgpack.encode(order_entry))
    alt Redis error
        Order Service->>User: 400 DB_ERROR_STR
    else
        Order Service->>User: 200 Item added and price updated
    end
```

# Checkout

```mermaid
sequenceDiagram
    actor User
    User->>Order Service: POST /checkout/<order_id>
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
        end
    end

    Order Service->>Order Service: Calculate item quantities
    loop For each item in order
        Order Service->>Stock Service: POST /stock/subtract/<item_id>/<quantity>
        Stock Service->>Stock Service: get_item_from_db(item_id)
        Stock Service->>Stock Service: db.get(item_id)
        alt Redis error
            Stock Service->>Order Service: 400 DB_ERROR_STR
            Order Service->>Order Service: rollback_stock(removed_items)
            Order Service->>User: 400 DB_ERROR_STR
        else
            Stock Service->>Stock Service: msgpack.decode(entry)
            alt Stock is insufficient
                Stock Service->>Order Service: 400 Out of stock
                Order Service->>Order Service: rollback_stock(removed_items)
                Order Service->>User: 400 Out of stock
            else
                Stock Service->>Order Service: 200 Stock updated
            end
        end
    end

    Order Service->>Payment Service: POST /pay/<user_id>/<total_cost>
    Payment Service->>Payment Service: get_user_from_db(user_id)
    Payment Service->>Payment Service: db.get(user_id)
    alt Redis error
        Payment Service->>Order Service: 400 DB_ERROR_STR
        Order Service->>Order Service: rollback_stock(removed_items)
        Order Service->>User: 400 DB_ERROR_STR
    else
        Payment Service->>Payment Service: msgpack.decode(entry)
        alt Insufficient credit
            Payment Service->>Order Service: 400 User out of credit
            Order Service->>Order Service: rollback_stock(removed_items)
            Order Service->>User: 400 User out of credit
        else
            Payment Service->>Order Service: 200 Credit updated
        end
    end

    Order Service->>Order Service: Mark order as paid
    Order Service->>Order Service: db.set(order_id, msgpack.encode(order_entry))
    alt Redis error
        Order Service->>User: 400 DB_ERROR_STR
    else
        Order Service->>User: 200 Checkout successful
    end
```