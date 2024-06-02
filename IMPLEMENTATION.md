**NOTE: documentation for `checkout_request` and `handle_checkout` are outdated.**
In the new system `check_out` request does not send the order item, but instead `handle_checkout` will http request them from Order Service, cause else it might be that you are handling an outdated order. Example: Have Order Service add an item to an order, but then before getting confirmation that this succeeded, initiate already checkout, which would contain outdated order items.

The global design is described in the figure below:
![Screenshot 2024-06-02 192717](https://github.com/mennohie/wdm24-team9/assets/62295338/767b026b-bb96-42d6-8a03-1272ba14662a)


# Prelude

- Changes made to the provided template services:
  - Only `Order Service` was modified.
  - Modified two functions: `addItem` and `checkout` in `Order Service`.
  - These two functions were the only synchronous functions in `Order Service` and across all services.
  - They were synchronous because they made HTTP queries to other services.
  - To prevent `Order Service` from blocking other HTTP queries, these two functions were made more asynchronous.
  - Achieved this using RabbitMQ.

# AddItem

## OLD

```mermaid
sequenceDiagram
    participant Client
    participant OrderService
    participant Database as DB
    participant StockService

    Client->>OrderService: POST /addItem/<order_id>/<item_id>/<quantity>
    OrderService->>Database: get_order_from_db(order_id)
    Database-->>OrderService: OrderValue

    OrderService->>StockService: GET /stock/find/{item_id}
    StockService-->>OrderService: item_reply (status 200)

    OrderService->>OrderService: Parse item_reply.json()
    OrderService->>OrderService: Update order_entry.items
    OrderService->>OrderService: Update order_entry.total_cost

    OrderService->>Database: db.set(order_id, msgpack.encode(order_entry))
    Database-->>OrderService: success

    OrderService->>Client: Response (status 200)
```

This is how the original function inside `order/app.py` looked like:

```py
@app.post('/addItem/<order_id>/<item_id>/<quantity>')
def add_item(order_id: str, item_id: str, quantity: int):
    # Get Order
    order_entry: OrderValue = get_order_from_db(order_id)
    
    # Item Exists?
    item_reply = send_get_request(f"{GATEWAY_URL}/stock/find/{item_id}")
    if item_reply.status_code != 200:
        abort(400, f"Item: {item_id} does not exist!")
    
    # Parse Response
    item_json: dict = item_reply.json()
    
    # Update Order Items
    order_entry.items.append((item_id, int(quantity)))
    
    # Update Order Cost
    order_entry.total_cost += int(quantity) * item_json["price"]
    
    # Save Order
    try:
        db.set(order_id, msgpack.encode(order_entry))
    except redis.exceptions.RedisError:
        return abort(400, DB_ERROR_STR)
    return Response(f"Item: {item_id} added to: {order_id} price updated to: {order_entry.total_cost}",
                    status=200)
```




## NEW

```mermaid
sequenceDiagram
    participant Client
    participant OrderService
    participant RabbitMQ as RabbitMQ
    participant RabbitMQConsumer as RabbitMQ Consumer
    participant StockService
    participant OrderService2 as OrderService (add_item_process)
    participant Database as DB

    Client->>OrderService: POST /addItem/<order_id>/<item_id>/<quantity>
    OrderService->>RabbitMQ: Publish message {"function": "handle_add_item", "args": [...]}
    OrderService->>Client: Response ({"success": "Item addition request sent"}, 200)

    RabbitMQ-->>RabbitMQConsumer: Message received
    RabbitMQConsumer->>StockService: GET /stock/find/{item_id}
    StockService-->>RabbitMQConsumer: item_details (status 200)

    RabbitMQConsumer->>OrderService2: POST /addItemProcess/<order_id>/<item_id>/<quantity>/<price>
    OrderService2->>Database: get_order_from_db(order_id)
    Database-->>OrderService2: OrderValue

    OrderService2->>OrderService2: Update order_entry.items
    OrderService2->>OrderService2: Update order_entry.total_cost
    OrderService2->>Database: db.set(order_id, msgpack.encode(order_entry))
    Database-->>OrderService2: success

    OrderService2->>RabbitMQConsumer: Response (status 200)
    RabbitMQConsumer->>System: Log "Item added successfully to order"
```

- The `add_item` logic is divided into three functions: `add_item_request`, `handle_add_item`, and `add_item_process`.
- `add_item_request` and `add_item_process` are part of `OrderService`.
- `handle_add_item` is part of `RabbitMQConsumer`.
- The HTTP query to `Stock Service` is now performed inside `handle_add_item` in `RabbitMQConsumer`.
- Steps:
  1. `add_item_request` publishes a message to RabbitMQ.
  2. RabbitMQConsumer reads the message and calls `handle_add_item`.
  3. `handle_add_item` performs the HTTP query to `Stock Service`.
  4. The result is sent back to `OrderService` by calling `add_item_process`.

```py
@app.post('/addItem/<order_id>/<item_id>/<quantity>')
def add_item_request(order_id: str, item_id: str, quantity: int):
    try:
        message = json.dumps({
            "function": "handle_add_item",
            "args": [order_id, item_id, quantity]
        })
        channel.basic_publish(exchange='', routing_key='main', body=message)
        return jsonify({"success": "Item addition request sent"}), 200
    except Exception as e:
        return jsonify({"error": "Failed to add item", "details": str(e)}), 500
```

```py
def handle_add_item(order_id, item_id, quantity):
    response = requests.get(f"{GATEWAY_URL}/stock/find/{item_id.strip()}")
    if response.status_code == 200:
        item_details = response.json()
        price = int(item_details['price'])
        
        add_response = requests.post(f"{GATEWAY_URL}/orders/addItemProcess/{order_id.strip()}/{item_id.strip()}/{quantity.strip()}/{price}")
        if add_response.status_code == 200:
            print("Item added successfully to order")
        else:
            print(f"Failed to add item to order, status code: {add_response.status_code}, response: {add_response.text}")
    else:
        print("Failed to retrieve item details")
```

```py
@app.post('/addItemProcess/<order_id>/<item_id>/<quantity>/<price>')
def add_item_process(order_id: str, item_id: str, quantity: int, price: int):
    try:
        quantity = int(quantity)
        price = int(price)
    
        order_entry: OrderValue = get_order_from_db(order_id)
        if not order_entry:
            return jsonify({"error": f"Order {order_id} not found"}), 404

        order_entry.items.append((item_id, quantity))
        order_entry.total_cost += quantity * price

        try:
            db.set(order_id, msgpack.encode(order_entry))
        except redis.exceptions.RedisError:
            return abort(400, DB_ERROR_STR)
        return Response(f"Item: {item_id} added to: {order_id}, price updated to: {order_entry.total_cost}", status=200)
    
    except Exception as e:
        return jsonify({"error": "Failed to add item", "details": str(e)}), 500
```



# Checkout

## OLD

```mermaid
sequenceDiagram
    participant Client
    participant OrderService
    participant Database as DB
    participant StockService
    participant PaymentService

    Client->>OrderService: POST /checkout/<order_id>
    OrderService->>Database: get_order_from_db(order_id)
    Database-->>OrderService: OrderValue

    OrderService->>OrderService: Calculate items_quantities
    loop Subtract stock for each item
        OrderService->>StockService: POST /stock/subtract/{item_id}/{quantity}
        alt stock available
            StockService-->>OrderService: stock_reply (status 200)
            OrderService->>OrderService: Add to removed_items
        else out of stock
            StockService-->>OrderService: stock_reply (error)
            OrderService->>StockService: rollback_stock(removed_items)
            OrderService->>Client: abort(400, "Out of stock on item_id: {item_id}")
        end
    end

    OrderService->>PaymentService: POST /payment/pay/{user_id}/{total_cost}
    alt credit available
        PaymentService-->>OrderService: user_reply (status 200)
        OrderService->>OrderService: order_entry.paid = True
        OrderService->>Database: db.set(order_id, msgpack.encode(order_entry))
        Database-->>OrderService: success
        OrderService->>Client: Response ("Checkout successful", status 200)
    else out of credit
        PaymentService-->>OrderService: user_reply (error)
        OrderService->>StockService: rollback_stock(removed_items)
        OrderService->>Client: abort(400, "User out of credit")
    end
```

This is how the original function inside `order/app.py` looked like:

```py
@app.post('/checkout/<order_id>')
def checkout(order_id: str):
    app.logger.debug(f"Checking out {order_id}")
    order_entry: OrderValue = get_order_from_db(order_id)
    # get the quantity per item
    items_quantities: dict[str, int] = defaultdict(int)
    for item_id, quantity in order_entry.items:
        items_quantities[item_id] += quantity
    # The removed items will contain the items that we already have successfully subtracted stock from
    # for rollback purposes.
    removed_items: list[tuple[str, int]] = []
    for item_id, quantity in items_quantities.items():
        stock_reply = send_post_request(f"{GATEWAY_URL}/stock/subtract/{item_id}/{quantity}")
        if stock_reply.status_code != 200:
            # If one item does not have enough stock we need to rollback
            rollback_stock(removed_items)
            abort(400, f'Out of stock on item_id: {item_id}')
        removed_items.append((item_id, quantity))
    user_reply = send_post_request(f"{GATEWAY_URL}/payment/pay/{order_entry.user_id}/{order_entry.total_cost}")
    if user_reply.status_code != 200:
        # If the user does not have enough credit we need to rollback all the item stock subtractions
        rollback_stock(removed_items)
        abort(400, "User out of credit")
    order_entry.paid = True
    try:
        db.set(order_id, msgpack.encode(order_entry))
    except redis.exceptions.RedisError:
        return abort(400, DB_ERROR_STR)
    app.logger.debug("Checkout successful")
    return Response("Checkout successful", status=200)
```

## NEW

```mermaid
sequenceDiagram
    participant Client
    participant OrderService as OrderService (checkout_request)
    participant RabbitMQ as RabbitMQ
    participant RabbitMQConsumer as RabbitMQ Consumer
    participant StockService
    participant PaymentService
    participant OrderService2 as OrderService (checkout_process)
    participant Database as DB

    Client->>OrderService: POST /checkout/<order_id>
    OrderService->>Database: get_order_from_db(order_id)
    Database-->>OrderService: OrderValue

    OrderService->>RabbitMQ: Publish message {"function": "handle_checkout", "args": [...]}
    OrderService->>Client: Response ({"success": "Checkout request sent"}, 202)

    RabbitMQ-->>RabbitMQConsumer: Message received
    RabbitMQConsumer->>RabbitMQConsumer: Calculate items_quantities

    loop Subtract stock for each item
        RabbitMQConsumer->>StockService: POST /stock/subtract/{item_id}/{quantity}
        alt stock available
            StockService-->>RabbitMQConsumer: stock_reply (status 200)
            RabbitMQConsumer->>RabbitMQConsumer: Add to removed_items
        else out of stock
            StockService-->>RabbitMQConsumer: stock_reply (error)
            RabbitMQConsumer->>StockService: rollback_stock(removed_items)
            RabbitMQConsumer->>System: Log "Out of stock on item_id: {item_id}"
        end
    end

    RabbitMQConsumer->>PaymentService: POST /payment/pay/{user_id}/{total_cost}
    alt credit available
        PaymentService-->>RabbitMQConsumer: payment_reply (status 200)

        RabbitMQConsumer->>OrderService2: POST /checkoutProcess/<order_id>
        OrderService2->>Database: get_order_from_db(order_id)
        Database-->>OrderService2: OrderValue

        OrderService2->>OrderService2: Update order_entry.paid = True
        OrderService2->>Database: db.set(order_id, msgpack.encode(order_entry))
        Database-->>OrderService2: success

        OrderService2->>RabbitMQConsumer: Response (status 200)
        RabbitMQConsumer->>System: Log "Checkout handled successfully"
    else out of credit
        PaymentService-->>RabbitMQConsumer: payment_reply (error)
        RabbitMQConsumer->>StockService: rollback_stock(removed_items)
        RabbitMQConsumer->>System: Log "User out of credit"
    end
```

- `checkout` logic is divided into two functions in `OrderService`: `checkout_request` and `checkout_process`.
- `checkout_request` initiates the checkout transaction by sending a message to RabbitMQ.
- `RabbitMQConsumer` handles the entire SAGA in the `handle_checkout` function.
- If the checkout is successful, `handle_checkout` calls `checkout_process` to mark the order as paid in `OrderService`.

```py
@app.post('/checkout/<order_id>')
def checkout_request(order_id: str):
    app.logger.debug(f"Initiating checkout for order {order_id}")
    correlation_id = str(uuid.uuid4())
    try:
        message = json.dumps({
            "function": "handle_checkout",
            "args": (order_id,)
        })

        # Publish Message
        queue = publisher.get_queue_for_order(publisher.get_user_id(order_id))
        publisher.publish(message, queue, correlation_id, "status")

        # Store request status
        value = msgpack.encode(RequestStatus(status='Pending'))
        db.set(correlation_id, value)

        return jsonify({"success": "Checkout request sent", "correlation_id": correlation_id}), 202
    except Exception as e:
        return jsonify({"error": "Failed to initiate checkout", "details": str(e)}), 500
```

```py
def handle_checkout(order_id: str):
    _, order_entry = get_request(f"{GATEWAY_URL}/orders/find/{order_id}")
    user_id, items, total_cost = order_entry["user_id"], order_entry["items"], order_entry["total_cost"]
    print(f"Handling checkout for {order_id}, {items}, User:{user_id}")

    # Calculate the quantity per item
    items_quantities = defaultdict(int)
    for item_id, quantity in items:
        items_quantities[item_id] += quantity

    removed_items = []
    paid = False
    try:
        # Try to pay
        payment_reply = post_request(f"{GATEWAY_URL}/payment/pay/{user_id}/{total_cost}")
        if payment_reply.status_code != 200:
            print(f"User out of credit: {user_id}")
            return True
        else:
            paid = True

        # Subtract stock for each item
        for item_id, quantity in items_quantities.items():
            stock_reply = post_request(f"{GATEWAY_URL}/stock/subtract/{item_id}/{quantity}")
            if stock_reply.status_code != 200:
                if paid:
                    rollback_payment(user_id, total_cost)
                rollback_stock(removed_items, order_id)
                print(f"Out of stock on item_id: {item_id}")
                return True

            removed_items.append((item_id, quantity))

        # Update order status to paid
        order_update_reply = post_request(f"{GATEWAY_URL}/orders/checkoutProcess/{order_id}")
        if order_update_reply.status_code != 200:
            if paid:
                rollback_payment(user_id, total_cost)
            rollback_stock(removed_items, order_id)
            print(f"Failed to update order status: {order_id}")
            return False

        print(f"Checkout handled successfully: {order_id}, calculated queue: {get_queue_for_order(user_id)}")
        return True

    except Exception as e:
        if paid:
            rollback_payment(user_id, total_cost)
        rollback_stock(removed_items, order_id)
        print(f"Failed to handle checkout: {str(e)}")
        return False


def rollback_payment(user_id: str, amount: int):
    print(f"Rolling back payment for user: {user_id}. Amount: {amount}")
    response = post_request(f"{GATEWAY_URL}/payment/add_funds/{user_id}/{amount}")


def rollback_stock(removed_items: list, order_id: str):
    print(f"Rolling back stock for order: {order_id}")
    for item_id, quantity in removed_items:
        print(f"Rollback {item_id} {quantity} times")
        _, current_stock = get_request(f"{GATEWAY_URL}/stock/find/{item_id}")
        current_stock = current_stock["stock"]
        print(f"Stock of {item_id} before rollback: {current_stock}")
        response = post_request(f"{GATEWAY_URL}/stock/add/{item_id}/{quantity}")
        print(f"Rollback response: {response.status_code}")
        _, current_stock = get_request(f"{GATEWAY_URL}/stock/find/{item_id}")
        current_stock = current_stock["stock"]
        print(f"Stock of {item_id} after rollback: {current_stock}")
```

```py
@app.post('/checkoutProcess/<order_id>')
def checkout_process(order_id: str):
    app.logger.debug(f"Saving order {order_id}")
    
    # Get Order
    order_entry: OrderValue = get_order_from_db(order_id)
    
    # Update Order
    order_entry.paid = True
    
    # Save Order
    try:
        db.set(order_id, msgpack.encode(order_entry))
    except redis.exceptions.RedisError:
        return abort(500, DB_ERROR_STR)
    
    app.logger.debug("Checkout successful for order {order_id}")
    return Response("Checkout successful", status=200)
```