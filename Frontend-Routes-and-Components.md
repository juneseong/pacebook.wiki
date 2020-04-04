Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * `Main`
    * `Footer`

## `Main` Components
* `/`
  * `Splash (when logged out)`
    * `SignInForm` 
    * `SignUpForm`
  * `Newsfeed (when logged in)`
    * `PostForm`
    * `PostIndex`
      * `PostIndexItem`
        * `CommentsList`
          * `CommentsListItem`
* `/users/:userId`
  * `Profile`
    * `About`
      * `AboutEditForm`
      * `Overview`
      * `WorkEducation`
      * `ContactInfo`
    * `Bio`
      * `BioEditForm`
    * `FriendsList`
      * `FriendsListItem`
    * `UserPost`
    * `PostForm`
    * `PostIndex`
      * `PostIndexItem`
        * `CommentsList`
          * `CommentsListItem`
* `/posts/:postId`
  * `PostIndexItem`
    * `CommentsList`
      * `CommentsListItem`