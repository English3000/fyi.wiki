```js

{
  entities: {
    users: {
      1: {
        id: 1,
        username: '',
        profile_pic: ''
      }
    },
    friendships: {
                   1: {
                     id: 1,
                     user_id: #,
                     friend_id: #
                   }, {...}
    },
    friend_requests: {
                       1: {
                         id: 1,
                         user_id: #,
                         friend_id: #
                       }, {...}
    },
    posts: [
             {
               id: 1,
               user_id: 1,
               body: #,
               // images: ['.jpg', '.gif'],
               likes: #,
               updated_at: //time
             }, {...}
    ],
    comments: [
                {
                  id: 1,
                  user_id: #,
                  post_id: #,
                  comment_id: #,
                  body: #,
                  likes: #,
                  updated_at: //time
                }, {...}
    ]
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