## Frontend

* `/gate` - sign in & sign up forms (clicking either form's button triggers corresp. AJAX req.)
* `/feed`
* `/users/:userId` - profile
* `/posts/:postId` - one post


## AJAX

### `users`
* `GET /api/session` - for `/gate`
* `POST /api/session` - sign in
* `POST /api/users` - sign up
* `DELETE /api/users/:id` - sign out
* `GET /api/users/:id` - for profile

### `posts`
* `GET /api/posts` - for `/feed`
* `GET /api/posts/:id` - post show
* `POST /api/posts` - create (or share?) post
* `PATCH /api/posts/:id` - update post
* `DELETE /api/posts/:id`

### `friends`
* `POST /api/friends` - to friend
* `DELETE /api/friends` - to unfriend

### `comments`
* `GET /api/posts/:id/comments`
* `PATCH /api/posts/:id/comments/:id` - update comment
* `DELETE /api/posts/:id/comments/:id` - delete comment


## Bonus

### `likes`
* `POST /api/likes` - to like
* `DELETE /api/likes` - to unlike