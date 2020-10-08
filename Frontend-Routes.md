## Frontend Routes

* `/`
   * `Home`
* `/login`
   * `SessionForm`
* `/SignUp`
   * `SessionForm`
* `/Anime`
   * `AnimeIndex`
* `/Anime/:animeId`
   * `AnimeIndex`
      * `AnimeIndexItem`
* `/Anime/:animeId/:videoId`
   * `AnimeIndex`
      * `VideoItem`
* `/bookmarks`
   * `AnimeIndexItem`