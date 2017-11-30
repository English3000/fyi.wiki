## Frontend

* `/` - sign in & sign up forms (clicking either form's button triggers corresp. AJAX req.)
* `/posts` - feed
* `/users/:userId` - profile


## AJAX

### `users`
* `POST /api/session` - sign in
* `POST /api/users` - sign up
* `GET /api/users/:id` - for profile

### `posts`
* `GET /api/posts`
* `POST /api/posts` - create (or share?) post
* (`PATCH /api/posts/:id` - update post)
* `DELETE /api/posts/:id`

### `friendships`
* `POST /api/friendships/` - to make friend request
* `PATCH /api/friendships/` - to accept friend request
* `DELETE /api/friendships` - to unfriend/reject friend request

### `comments`
* `GET /api/comments`
* (`PATCH /api/comments/:id` - update comment)
* `DELETE /api/comments/:id` - delete comment


## Bonus

### `likes`
* `POST /api/posts/:id/likes` - to like post
* `DELETE /api/posts/:id/likes` - to unlike post
* `POST /api/comments/:id/likes` - to like comment
* `DELETE /api/comments/:id/likes` - to unlike comment