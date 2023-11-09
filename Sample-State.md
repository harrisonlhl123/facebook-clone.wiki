```js
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "First day of App Academy! I feel very excited!",
        authorId: 10,
      },
      2: {
        id: 2,
        body: "Thanksgiving can't come sooner!",
        authorId: 9,
      },
      3: {
        id: 3,
        body: "Feeling exhausted, might take the day off.",
        authorId: 8,
      }
    },
    users: {
      10: {
        id: 10,
        email: "harrison@aa.io",
        imgUrl: null       
      },
      9: {
        id: 9,
        email: "allon@aa.io",
        imgUrl: null
      },
      8: {
        id: 8,
        email: "spencer@aa.io",
        imgUrl: null
      }
    },
    comments: {
        1: {
           id: 1, 
           userId: 10,
           postId: 1
        }
    }
    friends: {
        1: {
           id: 1, 
           userId: 10,
           friendId: 9
        },
        2: {
           id: 2, 
           userId: 9,
           friendId: 8
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Invalid email or password"],
    postForm: ["Posts can't be blank"],
  },
  session: { currentUserId: 9 }
}
```