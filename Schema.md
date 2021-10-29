# Postgres Database Schema
## `users`
| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `username`        | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `age`             | integer   | not null                  |
| `pronouns`        | string    |                           |
| `bio`             | text      |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `email, unique: true`
+ index on `username, unique: true`
+ index on `session_token, unique: true`
+ `has_many` association `pins`
+ `has_many` association `boards`

## `boards`
| Column Name       | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, indexed, primary key |
| `user_id`         | integer   | not null, indexed, foreign key |
| `title`           | string    | not null                       |
| `description`     | text      |                                |
| `boardcover_file` | string    | not null                       |
| `secret`          | boolean   | not null                       |
| `personalization` | boolean   | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
+ index on `user_id`
+ `belongs_to` association `users`
+ `has_many` association `board_pins`
+ `has_many` through `board_pins` association `pins`

## `pins`
| Column Name        | Data Type | Details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `user_id`          | integer   | not null, indexed, foreign key |
| `title`            | string    | not null                       |
| `description`      | text      | limit: 500                     |
| `alt_text`         | text      |                                |
| `board_id`         | integer   | indexed, foreign key           |
| `img_file`         | string    | not null                       |
| `destination_link` | string    |                                |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
+ index on `user_id`
+ index on `board_id`
+ `belongs_to` association `users` (user that created the pin)
+ `has_many` association `board_pins`
+ `has_many` through `board_pins` association `boards`


## `board_pins`
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, indexed, primary key |
| `board_id`   | integer   | not null, indexed              |
| `pin_id`     | integer   | not null, indexed              |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
+ index on `board_id`
+ index on `pin_id`
+ `belongs_to` association `boards`
+ `belongs_to` association `pins`

## `follows`
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, indexed, primary key |
| `follower_id` | integer   | not null, indexed, foreign key |
| `followee_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
+ index on `[:follower_id, :followee_id], unique: true`
+ index on `followee_id`
+ `follower_id` references `users`
+ `followee_id` references `users`