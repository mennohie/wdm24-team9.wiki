The global design is described in the figure below:
![Screenshot 2024-06-02 192717](https://github.com/mennohie/wdm24-team9/assets/62295338/767b026b-bb96-42d6-8a03-1272ba14662a)


# Prelude

- Changes made to the provided template services:
  - The `Order Service` was modified significantly.
  - Modified two functions: `addItem` and `checkout` in `Order Service`.
  - These two functions were the only synchronous functions in `Order Service` and across all services.
  - They were synchronous because they made HTTP queries to other services.
  - To prevent `Order Service` from blocking other HTTP queries, these two functions were made more asynchronous.
  - Achieved this using RabbitMQ.
  - Additionally the `Order Service` tracks the status of these two functions through a separate `status` messaging queue.
  - The `Stock Service` has some minor but significant changes.
  - Using `StrictRedis` and `redis_lock` the methods `create_item`, `add_stock` and `remove_stock` now employ locks during their operation.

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
    correlation_id = str(uuid.uuid4())
    try:
        message = json.dumps({
            "function": "handle_add_item",
            "args": [order_id, item_id, quantity]
        })
        queue = publisher.get_queue_for_order(publisher.get_user_id(order_id))
        if not publisher.connection.is_open:
            publisher.connect()
        publisher.publish(message, queue, correlation_id, "status")
        value = msgpack.encode(RequestStatus(status='Pending'))
        db.set(correlation_id, value)
        return jsonify({"success": "Item addition request sent", "correlation_id": correlation_id}), 200
    except Exception as e:
        print(e)
        return jsonify({"error": "Failed to add item", "details": str(e)}), 500```

```py
def handle_add_item(order_id, item_id, quantity):
    response, item_details = get_request(f"{GATEWAY_URL}/stock/find/{item_id.strip()}")
    if response.status_code == 200:
        item_details = response.json()
        price = int(item_details['price'])

        add_response = post_request(
            f"{GATEWAY_URL}/orders/addItemProcess/{order_id.strip()}/{item_id.strip()}/{quantity.strip()}/{price}")
        if add_response.status_code == 200:
            print(f"Item {item_id} added {quantity} times successfully to order {order_id}")
            return RequestStatusEnum.SUCCESS
        else:
            print(
                f"Failed to add item to order, status code: {add_response.status_code}, response: {add_response.text}")
            return RequestStatusEnum.RETRY
    else:
        print("Failed to retrieve item details. Item might not exist")
        return RequestStatusEnum.FAIL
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
    participant OrderService as Order Service
    participant RabbitMQ
    participant RabbitMQConsumer as RabbitMQ Consumer
    participant PaymentService as Payment Service
    participant StockService as Stock Service
    participant Database as DB

    Client->>OrderService: POST /checkout/<order_id>
    OrderService->>RabbitMQ: Publish message
    RabbitMQ->>RabbitMQConsumer: Deliver message
    RabbitMQConsumer->>OrderService: GET /orders/find/<order_id>
    OrderService->>RabbitMQConsumer: Order details
    RabbitMQConsumer->>PaymentService: POST /payment/pay/<user_id>/<total_cost>
    PaymentService->>RabbitMQConsumer: Payment status
    alt If payment successful
        loop For each item
            RabbitMQConsumer->>StockService: POST /stock/subtract/<item_id>/<quantity>
            StockService->>RabbitMQConsumer: Stock status
        end
        RabbitMQConsumer->>OrderService: POST /checkoutProcess/<order_id>
        OrderService->>Database: Save order as paid
        Database->>OrderService: Save confirmation
        OrderService->>RabbitMQConsumer: Update success
        RabbitMQConsumer->>Client: Checkout handled successfully
    else If payment or stock fails
        RabbitMQConsumer->>PaymentService: POST /payment/add_funds/<user_id>/<total_cost> (Rollback)
        loop For each removed item
            RabbitMQConsumer->>StockService: POST /stock/add/<item_id>/<quantity> (Rollback)
            StockService->>RabbitMQConsumer: Rollback status
        end
        RabbitMQConsumer->>Client: Failed to handle checkout
    end
```
(for readability, some details are left out)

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
            return RequestStatusEnum.FAIL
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
                return RequestStatusEnum.FAIL

            removed_items.append((item_id, quantity))

        # Update order status to paid
        order_update_reply = post_request(f"{GATEWAY_URL}/orders/checkoutProcess/{order_id}")
        if order_update_reply.status_code != 200:
            if paid:
                rollback_payment(user_id, total_cost)
            rollback_stock(removed_items, order_id)
            print(f"Failed to update order status: {order_id}")
            return RequestStatusEnum.RETRY

        print(f"Checkout handled successfully: {order_id}, calculated queue: {get_queue_for_order(user_id)}")
        return RequestStatusEnum.SUCCESS

    except Exception as e:
        if paid:
            rollback_payment(user_id, total_cost)
        rollback_stock(removed_items, order_id)
        print(f"Failed to handle checkout: {str(e)}")
        return RequestStatusEnum.FAIL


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

# Request Status

```mermaid
sequenceDiagram
    participant Client
    participant OrderService as Order Service
	participant Database as DB
    participant RabbitMQ
    participant RabbitMQConsumer as RabbitMQ Consumer  

    Client->>OrderService: POST /checkout/<order_id>
	OrderService-->OrderService: Generate correlation_id
    OrderService->>RabbitMQ: Publish message
	OrderService->>Database: Create RequestStatus(correlation_id, 'Pending')
	OrderService-->>Client: Response (status 200, correlation_id)
    RabbitMQ->>RabbitMQConsumer: Deliver message
    RabbitMQConsumer-->RabbitMQConsumer: Handle checkout
	alt Payment or Stock Failed
		RabbitMQConsumer->>RabbitMQ: Publish message {correlation_id, 'Failed'}
	else Update Order Failed
		RabbitMQConsumer->>RabbitMQ: Publish message {correlation_id, 'Retrying'}
	else Succesfull Checkout
		RabbitMQConsumer->>RabbitMQ: Publish message {correlation_id, 'Processed'}
	end
	RabbitMQ->>OrderService: Deliver message
	OrderService->>Database: Set RequestStatus(correlation_id, status)
	opt Client polling the request status
		Client->>OrderService: POST /status/<correlation_id>
		OrderService->>Database: get_status_from_db(correlation_id)
		alt RequestStatus available
			Database->>OrderService: RequestStatus
			OrderService-->>Client: Response (status 200, RequestStatus)
		else RequestStatus does not exist
			Database-->>OrderService: None
			OrderService-->>Client: Response (status 400)
		end
	end
```
Alongside being a publisher of messages the `Order Service` also consumes messages from a `status` queue. Upon an HTTP POST request to the `addItem` or `checkout` functions the response is determined by the ability to publish a message to the `RabbitMQ Service`. Thereafter the `handle_X` functions of the `rabbitMQConsumer` send an acknowledgement directly to the queue which does not get relayed back as a response to the original HTTP POST request. In order to still facilitate insights on request processing to the client a separate `status` queue is employed.

## Order Service
The request status is stored in the redis `order-db` using the following `Struct`:
```py
class RequestStatus(Struct):
    status: str
```

Upon a request the status is stored as follows:
```py
correlation_id = str(uuid.uuid4())
value = msgpack.encode(RequestStatus(status='Pending'))
db.set(correlation_id, value)
```

Receiving and handling status messages is done through a consumer that handles them as such:
```py
    def callback(self, ch, method, properties, body):
        status_data = json.loads(body)
        key = status_data['correlation_id']
        status = status_data['status']

        value = msgpack.encode(RequestStatus(status=status))
        try:
            db.set(key, value)
            ch.basic_ack(delivery_tag=method.delivery_tag)
            app.logger.debug(f'Request {key} is updated to {status}')
        except redis.exceptions.RedisError:
            print(DB_ERROR_STR)
            ch.basic_nack(delivery_tag=method.delivery_tag)
```

## RabbitMQConsumer Service
To differentiate states of the request handling the consumer uses the `RequestStatusEnum`:
```py
class RequestStatusEnum(Enum):
    SUCCESS = 1
    RETRY = 2
    FAIL = 3
```

Consuming the messages and handling the different states is done in the `consume_queue` function (leaving our lines for visibility):
```py
def consume_queue(self, queue: str, functions: dict):
### Left out lines on logic to receive a message 
	res = json.loads(body.decode())
	response = self.process(res, functions)

	# Prepare the status message
	status_message = {
		'status': 'Processed',
		'correlation_id': properties.correlation_id
	}

	# We signal that the message is received and processed, rabbitMQ will now remove it from the
	# queue or retry
	if response == RequestStatusEnum.SUCCESS:
		channel.basic_ack(delivery_tag=method.delivery_tag)
	elif response == RequestStatusEnum.FAIL:
		status_message['status'] = 'Failed'
		channel.basic_ack(delivery_tag=method.delivery_tag)
	else:
		# Try again later
		status_message['status'] = 'Retrying'
		channel.basic_nack(delivery_tag=method.delivery_tag)
	# Send the status message to the status queue
	self.send_status(properties.reply_to, status_message, channel)
### Left out lines that handle connection logic
```

# Stock Service
In our design parallel `rabbitMQConsumer`s could request the `Stock Service` simultaneously for the `create_item`, `add_stock` and `remove_stock` methods.
To facilitate concurrency in such a case the `Stock Database` has added locks during the function execution. Illustrated by the `create_item` definition here:
```py
@app.post('/item/create/<price>')
def create_item(price: int):
    with redis_lock.Lock(db, "create_item"):
        key = str(uuid.uuid4())
        app.logger.debug(f"Item: {key} created")
        value = msgpack.encode(StockValue(stock=0, price=int(price)))
        try:
            db.set(key, value)
        except redis.exceptions.RedisError:
            return abort(400, DB_ERROR_STR)
        return jsonify({'item_id': key})
```