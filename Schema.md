# Postgres Database Schema
## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`

## `carts`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `products`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `price`       | integer   | not null                       |
| `description` | string    | not null                       |
| `seller_id`     | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* `seller_id` references `users`
* index on `seller_id`

## `cart_items`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `product_id`  | integer   | not null, indexed, foreign key |
| `cart_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `product_id` references `products`
* index on `product_id`
* `cart_id` references `carts`
* index on `cart_id`

## `reviews`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `content`     | string    | not null                       |
| `rating`      | integer   | not null                       |
| `product_id`  | integer   | not null, indexed, foreign key |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `product_id` references `products`
* index on `product_id`
* `user_id` references `users`
* index on `user_id`
