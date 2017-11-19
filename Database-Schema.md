## `users`
attribute         | datatype | settings
-|-|-
`id`              | integer  | not null, primary key
`firstname`       | string   | not null
`lastname`        | string   | not null
`username`        | string   | not null, unique, indexed
`gender`          | string   | not null
`email`           | string   | not null
`phone`           | string   | not null
`d_o_b`           | date     | not null, min. age = 13
`profile_pic`     | string   |
`cover_photo`     | string   |
`password_digest` | string   | not null
`session_token`   | string   | not null, unique, indexed
`created_at`      | datetime | not null
`updated_at`      | datetime | not null


## `friends`
attribute         | datatype | settings
-|-|-
`id`              | integer  | not null, primary key
`user_id`         | integer  | not null, foreign key, indexed
`friend_id`       | integer  | not null, foreign key, indexed
`created_at`      | datetime | not null
`updated_at`      | datetime | not null

* `[:friend_id, :user_id], unique: true`


## `walls`
attribute         | datatype | settings
-|-|-
`id`              | integer  | not null, primary key
`user_id`         | integer  | not null, foreign key, unique, indexed


## `posts`
attribute         | datatype | settings
-|-|-
`id`              | integer  | not null, primary key
`user_id`         | integer  | not null, foreign key, indexed
`wall_id`         | integer  | not null, foreign key, indexed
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
`body`            | text     | not null
`created_at`      | datetime | not null
`updated_at`      | datetime | not null


## `replies`
attribute         | datatype | settings
-|-|-
`id`              | integer  | not null, primary key
`user_id`         | integer  | not null, foreign key, indexed
`comment_id`      | integer  | not null, foreign key, indexed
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