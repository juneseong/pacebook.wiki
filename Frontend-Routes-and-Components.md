Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * `Main`
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

### Frontend Routes
| Path                                    | Component       | Details                     |
| --------------------------------------- | --------------- | --------------------------- |
| `/`                                     | Splash          | Splash view                 |
| `/login`                                | SessionForm     | Log in form                 |
| `/signup`                               | SessionForm     | Sign up form                |
| `/users/:userId`                        | UserProfile     | User's profile              |
| `/users/:userId/about`                  | About           | User's about page           |
| `/users/:userId/friends`                | FriendsIndex    | User's friends              |
| `/users/:userId/posts`                  | UserPost        | User's wall posts           |
| `/users/:userId/posts/:postId/comments` | UserPostComment | User's wall posts' comments |
| `/posts`                                | PostIndex       | Newsfeed                    |
| `/posts/:postId/comments`               | PostComment     | Post's comments             |