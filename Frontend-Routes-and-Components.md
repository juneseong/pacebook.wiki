Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * `Main`
    * `Footer`

## `Main` Components
* `/`
  * `Splash` - _when logged out_
    * `SignInForm` 
    * `SignUpForm`
  * `Splash` - _when logged in_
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
    * `BioEditForm`
    * `FriendsList`
      * `FriendsListItem`
    * `UserPost`
    * `PostForm`
    * `PostIndex`
      * `PostIndexItem`
        * `CommentsList`
          * `CommentsListItem`
    * `ProfileDetail`
      * `ProfileEditForm`
* `/posts/:postId`
  * `PostForm`
  * `PostIndex`