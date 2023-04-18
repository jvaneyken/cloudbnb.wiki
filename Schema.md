# Postgres Database Schema

## `users`
|**column name**   | **data type**  |  **details** |
|---|---|---|
| `id`  | bigint  | not null, primary key   |
| `username`  | string  | not null  |
|  `email` | string  | not null, indexed, unique  |
|  `password_digest` | string  | not null  |
|  `session_token` | string  | not null, indexed, unique  |
|  `created_at` | datetime  | not null  |
|  `updated_at` | datetime  | not null  |

- index on `email`, unique: true
- index on `session_token`, unique: true
- `has_many reservations`
- `has_many reviews`

## `listings`
| **column name**  | **data type**  | **details**  |
|---|---|---|
| `id`  | bigint  | not null, primary key   |
| `heading`  | string  | not null, indexed  |
|  `user_id` |  bigint |  not null, indexed, foreign_key |
|  `location` | string  |  not null |

- index on `user_id`, unique: true
- `user_id` foreign key referencing `users` table primary key
- index on `heading`, unique: true


## `reservations`
| **column name**  | **data type**  | **details**  |
|---|---|---|
| `id`  | bigint  | not null, primary key   |
|  `user_id` | integer  |  not null, indexed, foreign key |
|  `price_per_night` | integer  |  not null |
| `check_in_date`  | date | not null  |
| `check_out_date`  | date  |  not null |
|  `num_guests` | integer  | not null  |

- index on `user_id`, unique: true
- `user_id` foreign key referencing `users` table primary key
- belongs_to `user`

## `locations`
| **column name**  | **data type**  | **details**  |
|---|---|---|
| `id`  | bigint  | not null, primary key   |
|  `name` | string  | not null  |
|  `description` | string  | not null  |


## `reviews`
| **column name**  | **data type**  | **details**  |
|---|---|---|
| `id`  | bigint  | not null, primary key   |
|  `user_id` | integer  | not null, indexed, foreign key  |
| `date`  | string  | not null  |
| `body`  | string  |  not null |

- index on `user_id`
- `belongs_to user`
