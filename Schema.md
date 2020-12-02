# Postgres Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `image`           | string    |                           |
| `link`            | string    |                           |
| `location`        | string    |                           |
| `catelog`         | array     |                           |
| `collection`      | array     |                           |
| `wishlist`        | array     |                           |
| `followers`       | array     |                           |
| `following`       | array     |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `music`

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`         | integer   | not null, primary key     |
| `owner_id`   | integer   | not null, foreign key     |
| `title`      | string    | not null, indexed, unique |
| `genre`      | string    | not null                  |
| `artwork`    | string    |                           |
| `price`      | integer   |                           |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |
* `owner_id` references `users`
* index on `owner_id`

## `stories`

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`         | integer   | not null, primary key     |
| `author_id`  | integer   | not null, foreign key     |
| `title`      | string    | not null                  |
| `body`       | string    | not null                  |
| `type`       | string    | not null                  |
* `author_id` references `users`
* index on `author_id`
