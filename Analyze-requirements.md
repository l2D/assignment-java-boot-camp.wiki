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

Search product workflow

<details>
<summary>Image (burning eyes) 🤩</summary>

[![](https://mermaid.ink/img/pako:eNrNksFuwjAMhl_FyolpbNqBUyU4rDCNC7B10y5IYBp3jdamXeLAKsS7L13DkEDaeT2kTvx_f2wre5FWkkQkLH060imNFb4bLJca_FejYZWqGjVDDGghLhRpvkwmbTIhsyVzmRzfL9r0GBk3aAl6C1NJl_JVJ-3W-GY0uk4ib4ImzaHuJLBpQGNJt9Brf4FIWq13jeDJkWlAemewHbgO5KrVr2Gn2J_9xB3rMU_fJEfWkHVF6AgLhmkGumLIKqfl8TYPxG1lWoJlZGdhcDeA2fxl9TB_nY2BvlKqWVW6A-hE-ps8GfqFQlkGzpEhxy2FsuCDml1lpAWlz6o_n0xB3iQo_ERCNJV_jeXtcfI8OfkquYbh8Hc_lf9gLJIYVWFFX5RkSlTSP8d9K10KzqmkpYh8KCnDtiSx1AcvdbVvjyZScWVElGFhqS_QcZU0OhURG0dHUXjSQXX4BgO29Ow)](https://mermaid-js.github.io/mermaid-live-editor/edit#pako:eNrNksFuwjAMhl_FyolpbNqBUyU4rDCNC7B10y5IYBp3jdamXeLAKsS7L13DkEDaeT2kTvx_f2wre5FWkkQkLH060imNFb4bLJca_FejYZWqGjVDDGghLhRpvkwmbTIhsyVzmRzfL9r0GBk3aAl6C1NJl_JVJ-3W-GY0uk4ib4ImzaHuJLBpQGNJt9Brf4FIWq13jeDJkWlAemewHbgO5KrVr2Gn2J_9xB3rMU_fJEfWkHVF6AgLhmkGumLIKqfl8TYPxG1lWoJlZGdhcDeA2fxl9TB_nY2BvlKqWVW6A-hE-ps8GfqFQlkGzpEhxy2FsuCDml1lpAWlz6o_n0xB3iQo_ERCNJV_jeXtcfI8OfkquYbh8Hc_lf9gLJIYVWFFX5RkSlTSP8d9K10KzqmkpYh8KCnDtiSx1AcvdbVvjyZScWVElGFhqS_QcZU0OhURG0dHUXjSQXX4BgO29Ow)
</details>

<details>
<summary>Mermaid code</summary>

```mermaid
sequenceDiagram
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
</details>