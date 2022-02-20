# Requirement

From `requirement.pdf`

<details>
<summary>Expand</summary>
<hr>

1. Users can search products by name
2. Users can view product's details
3. Users can add products to the cart/basket
4. Users can view data in cart/basket
5. Users can checkout
6. Users can give data/address in shipping details
7. Users can select payment methods
8. Users can confirm to order
9. Users can view the order summary
<hr>
</details>

# Question 
(Need more information but in this assignment, I'll assume in the next section)

<details>
<summary>Expand</summary>
<hr>

> 1. Users can search products by name
- User can filter/sort the search results? (e.g. category, price range, rating, review's counts)
- If can, what is the default filter/sort type? (From reference on `requirement.pdf` is `popularity`)
> 6. Users can give data/address in shipping details
- Could the invoice address same as the shipping address?
- Could the user can ship overseas?
- Could the user can choose a shipping method/provider?
> 7. Users can select payment methods
- Have you decided which payment gateway provider to use?
<hr>
</details>

# Assume
<details>
<summary>Expand</summary>
<hr>

>1. Users can search products by name
> - User can filter/sort the search results? (e.g. category, price range, rating, review's counts)

>- If can, what is the default filter/sort type? (From reference on `requirement.pdf` is `popularity`)

 Whether can or not depends on the times. ⏲️

> 6. Users can give data/address in shipping details
>- Could the invoice address same as the shipping address?

 Whether can or not depends on the times. ⏲️

>- Could the user can ship overseas?

No, users can ship only in Thailand

>- Could the user can choose a shipping method/provider?

No, because we don't have time to implement. 😅

> 7. Users can select payment methods
>- Have you decided which payment gateway provider to use?

For this phase, Only `Pay slip` will be available.
<hr>
</details>

# Domain

<details>
<summary>Expand</summary>
<hr>

1. Product
2. Customer
3. Cart
5. Order
6. Payment (PaySlip)
<hr>
</details>

# Workflow

<details>
<summary>Expand</summary>
<hr>

- Search product workflow

<details>
<summary>Image (burning eyes) 🤩</summary>

![image](https://user-images.githubusercontent.com/20911264/154645785-84a12598-172e-4624-86ac-e6cf17c22884.png)


</details>

<details>
<summary>Mermaid code</summary>

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant S as Server
    participant DBP as Database (Product)
    
    C->>+S: Search product by name. (name)
    S->>+DBP: Query data search `product_name` with `name`
    DBP->>-S: Query result
    alt If not found
    S-->>C: Send status 404 NOT_FOUND exception
    end
    S->>-C: Product list that have `name` keywords in `product_name`
    C->>+S: Select product. (productId)
    S->>+DBP: Query data WHERE `product_id` == `productId`
    DBP->>-S: Query result
    alt If not found
    S-->>C: Send status 404 NOT_FOUND exception
    end
    S->>-C: Product details
```
</details>
<hr>

- Add product to cart/basket workflow
<details>
<summary>Image (burning eyes) 🤩</summary>

![image](https://user-images.githubusercontent.com/20911264/154645655-7b567f73-3c59-4aa8-a3ad-3520b7c5d567.png)


</details>

<details>
<summary>Mermaid code</summary>

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant S as Server
    participant RDC as Database (Cart)

    C->>+S: Add product to cart (`productId`)
    S->>+RDC: Insert to user's cart with `productId`
    RDC->>-S: Result
    alt If failure
    S-->>C: Send status 500 INTERNAL_SERVER_ERROR exception
    end
    S->>-C: Send status 200 OK
```
</details>
<hr>

- View cart/basket workflow
<details>
<summary>Image (burning eyes) 🤩</summary>

![image](https://user-images.githubusercontent.com/20911264/154648040-84336776-fbdc-40f2-be25-8924fd0b14be.png)


</details>

<details>
<summary>Mermaid code</summary>

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant S as Server
    participant RDC as Database (Cart)
    participant DBP as Database (Product)

    C->>+S: View cart
    S->>+RDC: Query user's cart
    RDC->>-S: Query result
    alt If not found
    S-->>C: Send status 404 NOT_FOUND exception
    end
    S->>+DBP: Query product detail from [`product_id`]
    DBP->>-S: Query result
    loop Check each product query result
    alt If product not found
    S-->>S: Format product detail response (Add identifier/mark key or remove)
    end
    end
    S->>-C: User's cart detail
```
</details>
<hr>

- Checkout workflow
<details>
<summary>Image (burning eyes) 🤩</summary>

![image](https://user-images.githubusercontent.com/20911264/154835688-b5ed0727-1243-4c38-ae0f-4daefe670c6b.png)


</details>

<details>
<summary>Mermaid code</summary>

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant S as Server
    participant RDC as Database (Cart)
    participant DBP as Database (Product)
    participant DBO as Database (Order)
    participant DBT as Database (Payment)
    participant DBS as Database (Shipment)
    participant DBPM as Database (Promotion)

    C->>+C: Checkout
    alt Apply coupon
    C->>+S: Apply coupon
    S->>+DBPM: Query promotion detail
    DBPM->>-S: Query result
    S->>S: Check promotion's condition
    alt If not valid condition
    S-->>C: Send status 400, INVALID_REQUEST
    end
    S->>-C: Send status 200, OK
    end
    C->>-S: Create order request
    S->>+S: Check valid payment via Payment gateway
    alt If not valid
    S-->>C: Send status 402, PAYMENT_REQUIRED
    end
    S->>+DBO: Create order
    alt Failed to create order
    DBO-->>S: Result
    S-->>C: Send status 500, INTERNAL_SERVER_ERROR
    end
    DBO->>-S: Create order success
    S->>+DBT: Create payment
    DBT-->>-S: Payment result
    par Decrease product stock
    S->>+DBP: Decrease stock transaction
    DBP-->>-S: Transaction result
    and Create shipment order
    S->>+DBS: Create shipment order
    DBS-->>-S: Result
    and Update promotion
    S->>+DBPM: Update used promotion transaction
    DBPM-->>-S: Transaction result
    end
    S->>-C: Send status 200, OK
```
</details>
<hr>
</details>