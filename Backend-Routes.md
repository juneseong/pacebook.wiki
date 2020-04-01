## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed posts and for the user search feature
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - edit a user's information
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `posts`
* `POST /api/posts` - create a post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - remove a post
### `comments`
* `POST /api/posts/:post_id/comments` - create a comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - remove a comment
### `likes`
* `POST /api/posts/:post_id/likes` - like a post
* `DELETE /api/posts/:post_id/likes` - unlike a post
* `POST /api/comments/:comment_id/likes` - like a comment
* `DELETE /api/comments/:comment_id/likes` - unlike a comment
### `friendships`
* `POST /api/friendships` - send a friend request
* `DELETE /api/friendships/:id` - delete a friend or cancel a friend request