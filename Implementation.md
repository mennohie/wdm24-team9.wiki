* What changes did we make to the provided template services?
* We only modified `Order Service`.
* Inside `Order Service` we only modified the 2 functions: `addItem` and `checkout`.
* Both of these functions are the only functions inside `Order Service`, and the only functions of all services, that are synchronous.
* This is because these function make http queries to other services.
