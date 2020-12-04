# Components 
* `Root`
  * `App`
    * `NavBar`
    * `Sign Up`
    * `Sign In`
    * `Main Component`
    * `Footer`

# Routes
*  `/`
   * `Splash`
* `/discover`
  * `SongIndex`
    * `SongIndexItem`
* `/users/you`
  * `UserProfile`
  * `SongIndex`
    * `SongIndexItem`
* `/users/:user_id`
  * `UserProfile`
  * `SongIndex`
    * `SongIndexItem`
* `/song/new`
  * `SongForm`
* `/song/:song_id`
  * `SongShow`
    * `SongCommentIndex`
      * `SongCommentIndexItem`
