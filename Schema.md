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
| `name`  | string  | not null, indexed  |
|  user_id |  bigint |  not null, index, foreign_key |
|   |   |   |
|   |   |   |
|   |   |   |

## reservations
| **column name**  | **data type**  | **details**  |
|---|---|---|
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |

## locations
| **column name**  | **data type**  | **details**  |
|---|---|---|
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |

## reviews
| **column name**  | **data type**  | **details**  |
|---|---|---|
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
