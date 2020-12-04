# Postgres Database Schema 

# **`users`**
| **column name** | **data type** | **details**               |
|:---------------:|---------------|---------------------------|
| id              |    integer    | not null, primary key     |
| username        |     string    | not null, indexed, unique |
| display_name    |     string    | not null, indexed         |
| profile_picture |     string    |                           |
| profile_banner  |     string    |                           |
| description     |      text     |                           |
| password_digest |     string    | not null                  |
| session_token   |     string    | not null, indexed, unique |
* index on `username, unique: true`
* index on `session_token, unique: true`
* index on `display_name`
* `profile_picture` and `profile_banner` will be saved image urls if a user decides to have one. 

# **`songs`**
| **column name** | **data type** | **details**                    |
|:---------------:|---------------|--------------------------------|
| id              |    integer    | not null, primary key          |
| title           |     string    | not null, indexed              |
| description     |     body      |                                |
| user_id         |    integer    | not null, indexed, foreign key |
| genre           |     string    | not null, indexed              |
| duration        |     float     | not null                       |
* `user_id` references users
* index on `title`
* index on `user_id`
* index on `genre`

# **`comments`**
| **column name** | **data type** | **details**                    |
|:---------------:|---------------|--------------------------------|
| id              |    integer    | not null, primary key          |
| author_id       |    integer    | not null, indexed, foreign key |
| song_id         |    integer    | not null, indexed, foreign key |
| body            |     string    | not null                       |
| parent_id       |    integer    |                                |
* index on `author_id`
* index on `song_id`
* `author_id` references `users`
* `song_id` references `songs`
* `parent_id` references `comments` 
