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
      },
      2: {
        id: 2,
        firstName: "LaPunzico",
        lastName: "Hill",
        email: "lapunzico@ebaumsworld.com",
        birthDate: "April 20, 1988",
        gender: "",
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