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
| `birth_date`      | datetime  | not null                       |
| `gender`          | string    | not null                       |
| `city`            | string    |                                |
| `state`           | string    |                                |
| `school`          | string    |                                |
| `work`            | string    |                                |
| `bio`             | text      |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* index on `username`, `email`, `session_token`, unique: true
<br><br>
### `posts`
| column name  | data type | details                        |
| ------------ | --------- | ------------------------------ | 
| `id`         | integer   | not null, primary key          |
| `body`       | text      | not null                       |
| `user_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `user_id` references `users`
* index on `user_id`
<br><br>
### `comments`
| column name         | data type | details                        |
| ------------------- | --------- | ------------------------------ | 
| `id`                | integer   | not null, primary key          |
| `body`              | text      | not null                       |
| `parent_comment_id` | integer   | indexed, foreign key           |
| `user_id`           | integer   | not null, indexed, foreign key |
| `post_id`           | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
* `user_id` references `users`
* `post_id` references `posts`
* index on `parent_comment_id`, `user_id`, `post_id`
<br><br>
### `likes`
| column name     | data type | details                        |
| --------------- | --------- | ------------------------------ | 
| `id`            | integer   | not null, primary key          |
| `likeable_id`   | integer   | not null                       |
| `likeable_type` | string    | not null                       |
| `emoji_type`    | string    | not null                       |
| `user_id`       | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |
* `user_id` references `users`
* index on `user_id`
* index on [`likeable_id`, `likeable_type`]
<br><br>
### `friendships`
| column name     | data type | details                        |
| --------------- | --------- | ------------------------------ | 
| `id`            | integer   | not null, primary key          |
| `requester_id`  | integer   | not null, indexed, foreign key |
| `requestee_id`  | integer   | not null, indexed, foreign key |
| `status`        | boolean   | default: false                 |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |
* `requester_id`, `requestee_id` references `users`
* index on `requester_id`, `requestee_id`
* index on [`requester_id`, `requestee_id`], unique: true