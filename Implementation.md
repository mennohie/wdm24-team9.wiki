# Prelude

* What changes did we make to the provided template services?
* We only modified `Order Service`.
* Inside `Order Service` we modified the 2 functions: `addItem` and `checkout`.
* Both of these functions are the only functions inside `Order Service`, and the only functions of all services, that are synchronous.
* This is because these function make http queries to other services.
* To prevent `Order Service` from blocking other http queries being made to it, we made these 2 function more asynchronous.
* How? Using RabbitMQ.

# AddItem

## OLD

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

* In our adaption, this was broken down into 3 functions: `add_item_request`, `handle_add_item`, and `add_item_process`.
* `add_item_request` and `add_item_process` are inside OrderService.
* `handle_add_item` is inside RabbitMQConsumer.
* The logic is as follows, since `add_Item` previously contained a http query to Stock Service, this call is now made inside `handle_add_item` in RabbitMQConsumer.
* `add_item_request` publishes a message to RabbitMQ, which is read by RabbitMQConsumer, which calls the `handle_add_item` function to make the http query previously inside `addItem`. The result is then returned to `Order Service` by calling `add_item_process`.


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


