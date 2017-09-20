# Routes

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the information for a user
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - signs in a user
+ `DELETE /api/session` - signs out a user

### `tracks`
+ `GET /api/users/:userId/tracks` - returns all the tracks for a specific user
+ `GET /api/tracks/:id` - returns the information for a specific track
+ `POST /api/tracks/` - creates a track from the params if logged in
+ `DELETE /api/tracks/:id` - deletes the track if it belongs to the current user

### `charts`
+ `GET api/charts` returns an array of tracks(top 50) based on the params

### `search`
+ `GET api/search` returns an array of users and tracks based on the search query param

### `comments` 
+ `GET api/tracks/:trackId/comments` - returns an array of the comments associated with this track
+ `POST api/tracks/:trackId/comments` - adds a comment to this track
---
## Frontend Routes
+ `/login`
+ `/signup`
+ `/users/:userId` - user profile
+ `/upload` - upload a track
+ `/tracks/:trackId` - track show
+ `/charts` - top 50
+ `/search` - displays search results