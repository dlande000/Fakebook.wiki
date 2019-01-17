# Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Eric",
        lastName: "Swaney",
        email: "eswane@gmail.com",
        birthDate: "December 12, 1991",
        gender: "Male",
        friendsIds: [2]
        pendingfriendsIds: []
      },
      2: {
        id: 2,
        firstName: "LaPunzico",
        lastName: "Hill",
        email: "lapunzico@ebaumsworld.com",
        birthDate: "April 20, 1988",
        gender: "",
        friendsIds: [1]
        pendingfriendsIds: []
      },
    },
  posts: {
      1: {
        id: 1,
        body: "What a great website this is!",
        userIdLikes: [2],
        authorId: 1,
        receiverId: 2
      },
    },
  comments: {
      1: {
        id: 1,
        body: "Leaving comments is my favorite part."
        postId: 1,
        parentId: null,
        authorId: 2,
        userIdLikes: [1]
      },
      2: {
        id: 2,
        body: "Me too!"
        postId: 1,
        parentId: 1,
        authorId: 1,
        userIdLikes: []
      },
    },
  }, 
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comments cannot be blank"], ["You must be friends with someone to comment on their profile"]
  },
  session: { currentUserId: 1 }
}
```