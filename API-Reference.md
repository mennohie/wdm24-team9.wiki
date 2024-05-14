# Order Service

* Create an order for a user
* Delete an order
* Get information of an order
* Add an item to an order
* Delete an item from an order
* Complete an order

```mermaid
classDiagram
    class OrderService {
        POST /orders/create/[user_id]
        DELETE /orders/remove/[order_id]
        GET /orders/find/[order_id]
        POST /orders/addItem/[order_id]/[item_id]
        DELETE /orders/removeItem/[order_id]/[item_id]
        POST /orders/checkout/[order_id]
    }
```

# Stock Service

* Get item information
* Subtract item from stock
* Add item to stock
* Create and price a new item

```mermaid
classDiagram
    class StockService {
        GET /stock/find/[item_id]
        POST /stock/subtract/[item_id]/[amount]
        POST /stock/add/[item_id]/[amount]
        POST /stock/item/create/[price]
    }
```

# Payment Service

* Make payment, i.e. substrat order from user's credit
* Cancel payment of an order of a user
* Get payment status
* Add money to user credit
* Create user with 0 credit
* Get information of a user

```mermaid
classDiagram
    class PaymentService {
        +POST /payment/pay/[user_id]/[order_id]/[amount]
        +POST /payment/cancel/[user_id]/[order_id]
        +GET /payment/status/[user_id]/[order_id]
        +POST /payment/add_funds/[user_id]/[amount]
        +POST /payment/create_user
        +GET /payment/find_user/[user_id]
    }
```