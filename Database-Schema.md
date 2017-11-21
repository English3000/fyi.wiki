## `users`
attribute         | datatype | settings
-|-|-
`id`              | integer  | not null, primary key
`username`        | string   | not null, unique, indexed
`profile_pic`     | string   |
`cover_photo`     | string   |
`password_digest` | string   | not null
`session_token`   | string   | not null, unique, indexed
`created_at`      | datetime | not null
`updated_at`      | datetime | not null


## `friendships`
attribute         | datatype | settings
-|-|-
`id`              | integer  | not null, primary key
`user_id`         | integer  | not null, foreign key, indexed
`friend_id`       | integer  | not null, foreign key, indexed
`created_at`      | datetime | not null
`updated_at`      | datetime | not null

* `[:friend_id, :user_id], unique: true`


## `friend requests`
attribute         | datatype | settings
-|-|-
`id`              | integer  | not null, primary key
`user_id`         | integer  | not null, foreign key, indexed
`requested_id`    | integer  | not null, foreign key, indexed
`created_at`      | datetime | not null
`updated_at`      | datetime | not null

* `[:requested_id, :user_id], unique: true`


## `posts`
attribute         | datatype | settings
-|-|-
`id`              | integer  | not null, primary key
`user_id`         | integer  | not null, foreign key, indexed
`body`            | text     | not null
`image_url`       | string   |
`created_at`      | datetime | not null
`updated_at`      | datetime | not null


## `comments`
attribute         | datatype | settings
-|-|-
`id`              | integer  | not null, primary key
`user_id`         | integer  | not null, foreign key, indexed
`post_id`         | integer  | not null, foreign key, indexed
`comment_id`      | integer  | foreign key, indexed
`body`            | text     | not null
`created_at`      | datetime | not null
`updated_at`      | datetime | not null


## `likes`
attribute         | datatype | settings
-|-|-
`id`              | integer  | not null, primary key
`user_id`         | integer  | not null, foreign key, indexed
`post_id`         | integer  | foreign key, indexed
`comment_id`      | integer  | foreign key, indexed
`reply_id`        | integer  | foreign key, indexed

* `[:post_id, :user_id], unique: true`
* `[:comment_id, :user_id], unique: true`
* `[:reply_id, :user_id], unique: true`