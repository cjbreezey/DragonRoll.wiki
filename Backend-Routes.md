## Backend Routes

### HTML
* `GET / StaticPagesController#root`

### API Endpoints
**`users`**
* `POST /api/users` - Sign Up User

**`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

**`Anime`**
* `GET /api/animes` - returns list of all Animes available
* `GET /api/animes/:animeId` - returns specific Anime

**`videos`**
* `GET /api/video/id` - gets a particular video from Anime Title

**`bookmarks`**
* `GET /api/:userId/bookmarks` - gets a list of videos bookmarked
* `POST /api/:userId/bookmarks` - adds a video to bookmarks
* `DELETE /api/:userId/bookmarks` - removes a video from bookmarks