# Backend Routes
## HTML
- `GET /` - `StaticPagesController#root` 

## API Endpoints
### `Users`
- `POST /api/user` - sign up
- `GET /api/user` - gets user information
- `PATCH /api/user` - edit user email, password

## `Session`
- `POST /api/session` - login
- `DELETE /api/session` - logout

## `Profiles`
- `GET /api/user/:id/profiles` - returns current user's profiles
- `POST /api/user/:id/profiles` - creates a new profile for current user
- `GET /api/profiles/:id` - gets information for a specific profile when logged in
- `PATCH /api/profiles/:id` = edit profile information
- `DELETE /api/profiles/:id` = delete specific profile for current user

## `Lists`
- `GET /api/lists` - returns all movies in watchlist for specific profile
- `POST /api/lists` - add movie to list for current user
- `DELETE /api/lists/:listid` - delete movie from list for current user

## `Videos`
- `GET /api/videos` - returns all videos (homepage)
- `GET /api/videos/:videoId` = video description page

## `Genres`
- `GET /api/genres/:genreid` - returns all videos for the specific genre
