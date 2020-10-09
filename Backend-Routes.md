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
* `GET /api/animes/:anime_id` - returns specific Anime

**`videos`**
* `GET /api/video/id` - gets a particular video from Anime Title

**`bookmarks`**
* `GET /api/:user_id/bookmarks` - gets a list of videos bookmarked
* `POST /api/:user_id/bookmarks` - adds a video to bookmarks
* `DELETE /api/:user_id/bookmarks` - removes a video from bookmarks