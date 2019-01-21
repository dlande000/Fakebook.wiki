## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `FeedIndex`
    + `PostItem`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/users/:userId`
  + `ProfileComponent`
  + `PostIndex`
    + `PostIndexItem`
+ `/posts/new`
  + `PostForm`
+ `/posts/:postId`
  + `PostShow`
    + `CommentItem`
+ `/posts/:postId/edit`
  + `PostForm`