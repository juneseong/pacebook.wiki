Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * `Main`
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

### Frontend Routes
| Path                           | Component     | Details          |
| ------------------------------ | ------------- | ---------------- |
| `/`                            | Splash        | Splash view      |
| `/login`                       | SessionForm   | Log in form      |
| `/signup`                      | SessionForm   | Sign up form     |
| `/users/:userId`               | UserShow      | User's profile   |
| `/posts`                       | PostIndex     | News feed        |
| `/posts/new`                   | PostForm      | Create post form |
| `/posts/edit`                  | PostForm      | Edit post form   |
| `/posts/:postId/comments`      | Comment       | Post's comments  |
| `/posts/:postId/comments/new`  | CommentForm   | Create comment   |
| `/posts/:postId/comments/edit` | CommentForm   | Edit comment     |