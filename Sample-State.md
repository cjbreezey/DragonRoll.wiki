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
        description: "bluebirds also like blue potatoes",
        bookmarkId: null,
      },
      3: {
        id: 3,
        title: "Pokemon"
        description: "bluebirds are more like fruit",
        bookmarkId: 7,
      }
    },
    users: {
      11: {
        id: 11,
        username: "anime_lover123",       
      },
      7: {
        id: 7,
        username: "tickle_me_elmo",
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