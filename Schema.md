# Postgres Database Schema

### `Users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on `username, unique: true`
* index on `session_token, unique: true`

### `Animes`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| title       | string    | not null, indexed, unique |
| description | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
* index on `title, unique: true`

### `Tags`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| anime_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* anime_id references `anime`
* index on `anime_id, unique :true`

### `Bookmarks`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| anime_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `user_id` references `users`
* `anime_id` references `anime`
* index on `[:user_id, :anime_id], unique: true`
* index on `:anime_id, unique: true`