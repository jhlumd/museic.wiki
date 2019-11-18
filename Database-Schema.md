## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    |                           |
| `last_name`       | string    |                           |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password`        | string    | not null                  |
* index on `email, unique: true`
##  `snippets`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| `id`           | integer   | not null, primary key     |
| `title`        | string    | not null                  |
| `user_id`      | integer   | not null, indexed, foreign_key|
| `public`       | boolean   | not null                  |
* index on `user_id, unique: true`
* `author_id` references `users`
##  `claps`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| `id`           | integer   | not null, primary key     |
| `number`       | integer   | not null                  |
| `user_id`      | integer   | not null, indexed, foreign_key|
| `snippet_id`   | integer   | not null, indexed, foreign_key|
* index on `user_id, unique: true`
* index on `snippet_id, unique: true`
* `user_id` references `users`
* `snippet_id` references `snippets`
##  `fans`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| `id`           | integer   | not null, primary key     |
| `user_id`      | integer   | not null, indexed, foreign_key|
| `fan_id`       | integer   | not null, indexed, foreign_key|
* index on `user_id, unique: true`
* index on `fan_id, unique: true`
* `user_id` references `users`
* `fan_id` references `users`
## `comments`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, indexed, foreign_key |
| `snippet_id`  | integer   | not null, indexed, foreign_key |
| `parent_id`   | integer   | not null, indexed, foreign_key |
| `body`        | string    | not null              |
| `description` | text      | not null              |
* index on `user_id`
* index on `snippet_id`
* index on `parent_id`
* `user_id` references `users`
* `snippet_id` references `snippets`
* `parent_id` references `comments`
