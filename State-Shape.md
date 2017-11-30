```js

{
  entities: {
    users: {
      1: {
        id: 1,
        username: '',
        profile_pic: '',
        cover_photo: '',
        custom_link: '',
        friend_ids: [#, #],
        request_ids: []
      },
      2: {...}
    },
    content: {
      posts: {
        all_ids: [#, #, #],
        by_id: {
          1: {
            id: 1,
            user_id: #,
            body: "...",
            audience: "PUBLIC",
            comment_ids: [#, #]
          },
          2: {...}
        }
      },
      comments: {
        1: {
          id: 1,
          post_id: #,
          user_id: #,
          body: "..."
        }
      }
    }
  },
  /* ui: {
    loading: Boolean
  }, */
  errors: {
    session: ["Body can't be blank"]
  },
  session: {
    current_user: # //userId
  }
}

```