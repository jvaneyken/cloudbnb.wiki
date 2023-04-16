# Postgres Database Schema

## `users`
|**column name**   | **data type**  |  **details** |
|---|---|---|
| `id`  | bigint  | not null, primary key   |
| `username`  | string  | not null, indexed, unique  |
|  `email` | string  | not null, indexed, unique  |
|  `password_digest` | string  | not null  |
|  `session_token` | string  | not null, indexed, unique  |
|  `created_at` | datetime  | not null  |
|  `updated_at` | datetime  | not null  |

## listings
| **column name**  | **data type**  | **details**  |
|---|---|---|
| `id`  | bigint  | not null, primary key   |
| `heading`  | string  | not null, indexed  |
|  `user_id` |  bigint |  not null, index, foreign_key |
|  `location` | string  |  not null |
|  `reviews` |   |   |
|   |   |   |

## reservations
| **column name**  | **data type**  | **details**  |
|---|---|---|
| `id`  | bigint  | not null, primary key   |
|  `user_id` | integer  |  not null, indexed, foreign key |
|  `price_per_night` | integer  |  not null |
| `check_in_date`  | string | not null  |
| `check_out_date  | string  |  not null |
|  `num_guests` | integer  | not null  |


## locations
| **column name**  | **data type**  | **details**  |
|---|---|---|
| `id`  | bigint  | not null, primary key   |
|  `name` | string  | not null  |
|  `description` | string  | not null  |
|   |   |   |
|   |   |   |
|   |   |   |

## reviews
| **column name**  | **data type**  | **details**  |
|---|---|---|
| `id`  | bigint  | not null, primary key   |
|  `user_id` | integer  | not null, indexed, foreign key  |
| `date'  | string  | not null  |
| `body`  | string  |  not null |
|   |   |   |
