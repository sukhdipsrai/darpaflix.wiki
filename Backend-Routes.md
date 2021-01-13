### HTML
* GET / Static Page Controller 

## API Endpoints
### `users`
* GET api/users - gets profiles of the user when logged in
* POST api/users - sign up the user

### `session`
* POST /api/session - logs in user
* DELETE /api/session -logs out user

### `profiles`
* PATCH /api/profiles - make changes to a user's profile, like display name and image
* GEt /api/profiles/:user_id/:profile:id - get the data for a particular user profile

### `media`
*  GET /api/media - returns the data for all TV shows and Movies
* GET /api/media/:query - returns the data for TV show and Movies that match the query

### `episodes`
*  GET /api/tv_show_episode/:show_id - get all season and episode data for a given show id

