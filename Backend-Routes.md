# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user's feed
+ `GET /api/users/:id` - returns the user's profile
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `posts`
+ `GET /api/posts` - returns the user's feed
+ `GET /api/posts/:id` - returns a post
+ `POST /api/posts` - creates a post
+ `PATCH /api/posts/:id` - edits a post
+ `DELETE /api/posts/:id` - removes a posts

### `comments`
+ `GET /api/posts/:id/comments` - returns all comments to a post
+ `GET /api/comments/:id` - returns a comment
+ `POST /api/posts/:id/comments` - creates a comment to a post
+ `PATCH /api/comments/:id` - edits a comment
+ `DELETE /api/comments/:id` - removes a comment

### `likes`
+ `POST /api/posts/:post_id/likes` - like a post
+ `DELETE /api/posts/:post_id/likes` - unlike a post
+ `POST /api/comments/:comment_id/likes` - like a post
+ `DELETE /api/comments/:comment_id/likes` - unlike a post