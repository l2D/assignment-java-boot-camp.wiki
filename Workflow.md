## Simple flow
<details>
<summary>Expand to view image</summary>

![image](https://user-images.githubusercontent.com/20911264/155893818-70fe4472-cfd8-4663-b8fc-01dd978259f6.png)

</details>

Mermaid code:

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

<hr>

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