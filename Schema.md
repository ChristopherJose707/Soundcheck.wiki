# Postgres Database Schema 

# **`users`**
| **column name** | **data type** | **details**               |
|:---------------:|---------------|---------------------------|
| id              |    integer    | not null, primary key     |
| username        |     string    | not null, indexed, unique |
| password_digest |     string    | not null                  |
| session_token   |     string    | not null, indexed, unique |
* index on `username, unique: true`
* index on `session_token, unique: true`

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

# **`likes`**
| **column name** | **data type** | **details**           |
|:---------------:|---------------|-----------------------|
| id              |    integer    | not null, primary key |
| user_id         |    integer    | not null, foreign key |
| song_id         |    integer    | not null, foreign key |
* `user_id` references `users`
* `song_id` references `songs`
* index on `[:user_id, :song_id], unique: true`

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

# **`followers`**
| **column name** | **data type** | **details**                    |
|:---------------:|---------------|--------------------------------|
| id              |    integer    | not null, primary key          |
| user_id         |    integer    | not null, indexed, foreign key |
| follower_id     |    integer    | not null, indexed, foreign key |
* `user_id` references `users`
* `follower_id` references `users`
* index on `follower_id`
* index on `user_id`
* index on `[:follower_id, :user_id], unique: true`

