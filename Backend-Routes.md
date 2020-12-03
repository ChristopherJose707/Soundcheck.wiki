# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints

## `users`
* `GET /api/users` - returns user information
* `POST /api/users` - sign up 
* `POST /api/session` - login user
* `DELETE /api/session` - log out user

## `songs`
* `GET /api/songs` - returns songs of the user (using :user_id)
* `GET /api/songs/:song_id` - return a song by :song_id
* `POST /api/songs` - creates a song 
* `PATCH /api/songs/:song_id` - edit song information
* `DELETE /api/songs/:song_id` - delete a song

## `likes`
* `POST /api/likes` - likes or unlikes a song

## `comments`
* `GET /api/comments/` - returns all comments for a song
* `POST /api/comments/` - create a comment 
* `DELETE /api/coomments/:comment_id - delete a comment

## `followers`
* `POST /api/followers` - add or remove a follower 