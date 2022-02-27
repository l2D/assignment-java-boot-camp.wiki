## Scenario

<details>
<summary>Expand</summary>

1. User search product by `product_name`
   - Visible:
     - User input on search box
   - Invisible:
     - Logic:
       - Initialize
       - Search by product's name
         - e.g. `GET /products?search={input}`
     - DB:
       - Query from `products` table where `product_name`
2. User view product details
   - Visible:
     - User click on product card
   - Invisible:
     - Logic:
       - Client sent `product_uid` via API (GET)
         - e.g. `GET /products/{product_uid}`
     - DB:
       - Query from `products` table where `product_uid`
3. User add product to cart
    - Visible:
      - User click `Add to cart` button
    - Invisible:
      - Logic:
        - Client sent `product_uid` via API (POST)
          - e.g. `POST /carts`, body: `{ productUid: product_uid }`
    - DB:
      - Insert `user_uid`, `product_uid`, ... to `carts` table
4. User view their cart details
    - Visible:
      - User click `Cart` button
    - Invisible:
      - Logic:
        - Client call API (GET)
          - e.g. `GET /carts/{user_uid}`
            - Note: Actually, I'll use authorization header to detect the user's cart but I'll make this simply by using `user_uid` as a path parameter
        - Re-calculate total prices from latest product detail
5. User checkout the cart
    - Visible:
      - a. User click `Checkout` button
      - b. User provide shipping address
      - c. User select payment method
      - c. (Optional) user provide promotion code
      - d. User click `Confirm`
    - Invisible:
        - Client send create order request via API (POST)
          - e.g. `POST /orders`, body: `{ user_uid, cart_uid, ... }`
6. User get invoice details
    - Visible:
      - User redirect to invoice page
    - Invisible:
      - After create order successfully, create invoice based on order details

</details>

## Simple flow
<details>
<summary>Expand</summary>

![image](https://user-images.githubusercontent.com/20911264/155893818-70fe4472-cfd8-4663-b8fc-01dd978259f6.png)


```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant C as System

    U ->> C: View cart
    C ->> U: Cart's detail
    U ->> C: Checkout
    C ->> U: Shipping address form & order summary
    U ->> C: Fill shipping address
    C ->> U: Payment method form
    alt Apply promotion
    U -->> C: Apply promotion code
    C ->> C: Verify promotion code
    C -->> U: Promotion applied / Not applied
    end
    U ->> C: Select method & Fill payment data
    U ->> C: Confirm
    C ->> U: Order created
    C ->> U: Invoice details
```
</details>

### Test case for `Product`

<details>
<summary>Expand</summary>
<hr>

- Should get list of product
- Should get product by `product_id`
- Should decrease product's stock by `quantity`
<hr>
</details>

### Test case for `Cart`

<details>
<summary>Expand</summary>
<hr>

- Should get list of product in user's cart
- Should add product to cart
- Should remove product from cart
<hr>
</details>

### Test case for `Customer`

<details>
<summary>Expand</summary>
<hr>

- Should add addresses to customer
<hr>
</details>

### Test case for `Order`

<details>
<summary>Expand</summary>
<hr>

- Should get order detail by `order_id`
- Should update order status
- Should get order history by `customer_uid`
- Should create order by valid inputs
<hr>
</details>

### Test case for `Promotion`

<details>
<summary>Expand</summary>
<hr>

- Should get promotion detail by `promotion_code`
- Should update usage statistics
<hr>
</details>

### Test case for `Payment`

<details>
<summary>Expand</summary>
<hr>

- Should create payment details
- Should add payment details to order
- Should update payment status
<hr>
</details>

### Test case for `Invoice`

<details>
<summary>Expand</summary>
<hr>

- Should create invoice details
<hr>
</details>