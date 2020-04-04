Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * `Main`
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

### `Main` Components
* `/`
  * `Splash` (_when logged out_)
    * `SignInForm` 
    * `SignUpForm`
  * `Splash` (_when logged in_)
    * `PostForm`
    * `PostIndex`
* `/users/:userId`
  * `UserProfile`
    * `UserAbout`
    * `UserFriends`
    * `UserPost`
    * `PostForm`
    * `PostIndex`
      * `PostIndexItem`
        * `CommentsList`
          * `CommentsListItem`
    * `ProfileDetail`
      * `ProfileEditForm`
    * `FriendsList`
      * `FriendsListItem`
* `/posts/:postId`
  * `PostForm`
  * `PostIndex`