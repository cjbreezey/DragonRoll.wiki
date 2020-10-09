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
* `/Anime/:animeId/:video_id`
   * `AnimeIndex`
      * `VideoItem`
* `/bookmarks`
   * `AnimeIndexItem`