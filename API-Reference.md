```mermaid
classDiagram
    direction LR
    class OrderService {
        POST /orders/create/[user_id]
        DELETE /orders/remove/[order_id]
        GET /orders/find/[order_id]
        POST /orders/addItem/[order_id]/[item_id]
        DELETE /orders/removeItem/[order_id]/[item_id]
        POST /orders/checkout/[order_id]
    }

    class StockService {
        GET /stock/find/[item_id]
        POST /stock/subtract/[item_id]/[amount]
        POST /stock/add/[item_id]/[amount]
        POST /stock/item/create/[price]
    }

    class PaymentService {
        +POST /payment/pay/[user_id]/[order_id]/[amount]
        +POST /payment/cancel/[user_id]/[order_id]
        +GET /payment/status/[user_id]/[order_id]
        +POST /payment/add_funds/[user_id]/[amount]
        +POST /payment/create_user
        +GET /payment/find_user/[user_id]
    }
```