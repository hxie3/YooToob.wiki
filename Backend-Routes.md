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
- `POST /api/videos` - Creates a video
- `GET /api/videos/:id` - Retrieves specific video
- `PATCH /api/videos/:id` - Updates specific video
- `DELETE /api/video/:id` - Remove specific video
### `comments`
- `POST /api/videos/:video_id/comments` - Creates a comment for specific video
- `PATCH /api/comments/:id` - Edits a comment
- `DELETE /api/comments/:id` - Deletes a comment
### `likes`
- `POST /api/video/:video_id/likes` - Like/Dislike a video
- `PATCH /api/likes/:id` - Like/Dislike to Dislike/Like
- `DELETE /api/likes/:id` - Remove Like/Dislike from a video