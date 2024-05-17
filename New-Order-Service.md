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
            Order Service->>RabbitMQ: Publish message {function: "find_item", args: [item_id]}
        end
    end
    RabbitMQ->>RabbitMQConsumer: Deliver message {function: "find_item", args: [item_id]}
    RabbitMQConsumer->>Stock Service: Invoke find_item(item_id)
    Stock Service->>Stock Service: get_item_from_db(item_id)
    Stock Service->>Stock Service: db.get(item_id)
    alt Redis error
        Stock Service->>RabbitMQConsumer: 400 DB_ERROR_STR
        RabbitMQConsumer->>Order Service: Error processing request
        Order Service->>User: 400 DB_ERROR_STR
    else
        Stock Service->>Stock Service: msgpack.decode(entry)
        alt Entry is None
            Stock Service->>RabbitMQConsumer: 400 Item not found
            RabbitMQConsumer->>Order Service: Error processing request
            Order Service->>User: 400 Item not found
        else
            Stock Service->>RabbitMQConsumer: 200 {stock, price}
            RabbitMQConsumer->>RabbitMQ: Publish message {order_id, item_id, quantity, price}
        end
    end
    RabbitMQ->>Order Service: Receive updated data {order_id, item_id, quantity, price}
    Order Service->>Order Service: Append item and update total cost
    Order Service->>Order Service: db.set(order_id, msgpack.encode(order_entry))
    alt Redis error
        Order Service->>User: 400 DB_ERROR_STR
    else
        Order Service->>User: 200 Item added and price updated
    end
```
