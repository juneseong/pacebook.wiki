### `users`
| column name       | data type | details                        |
| ----------------- | --------- | ------------------------------ | 
| `id`              | integer   | not null, primary key          |
| `username`        | string    | not null, indexed, unique      |
| `email`           | string    | not null, indexed, unique      |
| `password_digest` | string    | not null                       |
| `session_token`   | string    | not null, indexed, unique      |
| `first_name`      | string    | not null                       |
| `last_name`       | string    | not null                       |
| `birthdate`       | datetime  | not null                       |
| `gender`          | string    | not null                       |
| `prof_photo_id`   | integer   | not null, indexed, foreign key |
| `cover_photo_id`  | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* index on `username`, `email`, `session_token`, unique: true
