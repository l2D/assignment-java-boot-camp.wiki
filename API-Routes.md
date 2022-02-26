## API routes

### Product

<details>

- Get list of products (Latest)
  - GET http://localhost:8080/products
    - Success: 200
    - Failure: 500
- Get product details by `product_uid`
  - GET http://localhost:8080/products/:product_uid
    - Success: 200
    - Failure: 404/500
- Decrease product stock by `product_uid`
  - PUT http://localhost:8080/products/:product_uid
    - Body:
      - quantity: number
    - Success: 200
    - Failure: 400/500
</details>

### Cart

<details>

- Get cart details by `user_uid`
  - GET http://localhost:8080/cart/:user_uid
    - Success: 200
    - Failure: 404/500
- Add product to cart
  - POST http://localhost:8080/cart/:user_uid/products
    - Body:
      - product_uid: string
      - quantity: number
    - Success: 200
    - Failure: 400/500
- Update quantity of product in cart
  - PUT http://localhost:8080/cart/:user_uid/products
    - Body:
      - product_uid: string
      - quantity: number
    - Success: 200
    - Failure: 400/500
- Remove product from cart
  - DELETE http://localhost:8080/cart/:user_uid/products/:product_uid
    - Success: 200
    - Failure: 400/500
</details>

### Promotion

<details>

- Get promotion details
  - GET http://localhost:8080/promotions/:promotion_code
    - Success: 200
    - Failure: 404/500
</details>

### Order

<details>

- Create order
  - POST http://localhost:8080/orders
    - Body:
      - products: array of objects
        - product_uid: string
        - quantity: number
        - total_price: number
        - unit_price: number
      - customer_uid: string
      - promotion_code: string 
      - payment_method: string
    - Success: 200
    - Failure: 400/500
- Update status of order
  - PUT http://localhost:8080/orders/:order_uid
    - Body:
      - status: string
    - Success: 200
    - Failure: 400/500
- Cancel order (Soft delete & update status)
  - DELETE http://localhost:8080/orders/:order_uid
    - Success: 200
    - Failure: 400/500
</details>

### Payment

<details>

- Create payment
  - POST http://localhost:8080/payments
    - Body:
      - order_uid: string
      - payment_method: string
      - payment_amount: number
    - Success: 200
    - Failure: 400/500
- Update status of payment
  - PUT http://localhost:8080/payments/:payment_uid
    - Body:
      - status: string
    - Success: 200
    - Failure: 400/500
</details>