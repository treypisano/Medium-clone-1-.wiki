# Sample State

```js
{
  entities:{
    articles: {
      1: {
        id: 1,
        body: "this is an article about how to sell a rolex etc...",
        authorId: 1,
        tagId: [1],
      }
    },
    users: {
      1: {
        id: 1,
        username: "rolex-guy-bill-nye",
      }
    },
    tags: {
      1: {
        id: 1,
        tagName: "finance",
      }
    },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Username or password is incorrect"],
    articleForm: ["Article must be more than 100 words"],
  },
  session: { currentUserId: 10 }
  }
}
```