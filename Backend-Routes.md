# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints

## `users`
* `GET /api/users` - index of all users information
* `GET /api/users/:id` - returns a user
* `PATCH /api/users/:id` - edit a user
* `POST /api/users` - sign up 
* `POST /api/session` - login user
* `DELETE /api/session` - log out user

## `songs`
* `GET /api/users/:user_id/songs` - returns songs of the user
* `GET /api/songs` -  returns all songs 
* `GET /api/songs/:song_id` - return a song by :song_id
* `POST /api/songs` - creates a song 
* `PATCH /api/songs/:song_id` - edit song information
* `DELETE /api/songs/:song_id` - delete a song

## `comments`
* `POST /api/comments/` - create a comment 
* `GET /api/comments/` - get all comments 
* `DELETE /api/comments/:comment_id` - delete a comment
