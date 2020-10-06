```js
{
  entities: {
    animes: {
      1: {
        id: 1,
        title: "Naruto"
        description: "Anime is nice",
        bookmarkId: 11,
      },
      2: {
        id: 2,
        title: "God of High School"
        body: "bluebirds also like blue potatoes",
        bookmarkId: null,
      },
      3: {
        id: 3,
        title: "Pokemon"
        body: "bluebirds are more like fruit",
        bookmarkId: 7,
      }
    },
    users: {
      11: {
        id: 11,
        username: "jd eats booty",       
      },
      7: {
        id: 7,
        username: "jon the fuccboi",
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 7 }
}
```