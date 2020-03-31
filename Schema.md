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
| `intro_message`   | string    |                                |
| `prof_photo_url`  | integer   |                                |
| `cover_photo_url` | integer   |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* index on `username`, `email`, `session_token`, unique: true
<br><br>
### `posts`
| column name  | data type | details                        |
| ------------ | --------- | ------------------------------ | 
| `id`         | integer   | not null, primary key          |
| `body`       | string    | not null                       |
| `photo_url`  | integer   |                                |
| `user_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `user_id` references `users`
* index on `user_id`
<br><br>
### `comments`
| column name  | data type | details                        |
| ------------ | --------- | ------------------------------ | 
| `id`         | integer   | not null, primary key          |
| `body`       | string    | not null                       |
| `user_id`    | integer   | not null, indexed, foreign key |
| `post_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `user_id` references `users`
* `post_id` references `posts`
* index on `user_id`, `post_id`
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
| `user_id`       | integer   | not null, indexed, foreign key |
| `other_user_id` | integer   | not null, indexed, foreign key |
| `status`        | boolean   | default: false                 |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |
* `user_id`, `other_user_id` references `users`
* index on `user_id`, `other_user_id`
* index on [`user_id`, `other_user_id`], unique: true