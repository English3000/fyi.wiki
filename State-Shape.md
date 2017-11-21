```js

{
  entities: {
    users: {
      1: {
        id: 1,
        first_name: '',
        last_name: '',
        profile_pic: ''
      }
    },
    friends: {
      1: {
        id: 1,
        user_id: #,
        friend_id: #
      }
    },
    posts: {
      1: {
        id: 1,
        user_id: 1,
        body: #,
        // images: ['.jpg', '.gif'],
        likes: #
      }
    },
    comments: {
      1: {
        id: 1,
        user_id: #,
        post_id: #,
        body: #,
        likes: #
      }
    }
  },
  ui: {
    loading: Boolean
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: {
    current_user: # //userId
  }
}

```