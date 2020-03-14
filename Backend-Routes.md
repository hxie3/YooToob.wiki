## HTML
- `GET / StaticPagesController#root`
## API Endpoints
### `users`
- `GET /api/users/:id` - Fetches User
- `POST /api/users` - Sign Up
### `session`
- `POST /api/session` - Sign In
- `DELETE /api/session` - Sign Out
### `videos`
- `GET /api/videos` - Fetches all videos
- `GET /api/videos/search` - Fetches videos that match query inside searchbar
- `POST /api/videos` - Creates a video
- `GET /api/videos/:id` - Retrieves specific video
- `PATCH /api/videos/:id` - Updates specific video
- `PUT /api/videos/updateViews` - Increments a video's views by 1
- `DELETE /api/videos/:id` - Remove specific video
### `comments`
- `GET /api/comments` - Fetches all comments
- `GET /api/comments/:id` - Fetches a specific comment
- `POST /api/comments` - Creates a comment
- `PATCH /api/comments/:id` - Edits a comment
- `DELETE /api/comments/:id` - Deletes a comment
### `likes`
- `POST /api/likes` - Like/Dislike a video
- `PATCH /api/likes/:id` - Like/Dislike to Dislike/Like
- `DELETE /api/likes/:id` - Remove Like/Dislike from a video