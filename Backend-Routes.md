# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of uploaded videos
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `videos`
+ `GET /api/videos` - returns relevant videos (filtered by `data`/`params`)
+ `GET /api/videos/:id` - returns video
+ `GET /api/videos/new` - upload video
+ `POST /api/videos` - creates a video with description and title
+ `GET /api/videos/:id/edit` -edit video
+ `PATCH /api/videos/:id` - updates a video
+ `DELETE /api/videos/:id` - remove a video

### `likes`
+ `POST /api/videos/:video_id/likes` - like a video
+ `DELETE /api/videos/:video_id/likes` - remove like from video

### `dislikes`
+ `POST /api/videos/:video_id/dislikes` - dislike a video
+ `DELETE /api/videos/:video_id/dislikes` - remove dislike from video

### `comments`
+ `POST /api/videos/:video_id/comments` - creates a comment
+ `DELETE /api/videos/:video_id/comments/:id` - remove a comment

### `upvotes`
+ `POST /api/videos/:video_id/comments/:comment_id/upvotes` - upvote a comment
+ `DELETE /api/videos/:video_id/comments/:comment_id/upvotes` - remove upvote from comment

### `downvotes`
+ `POST /api/videos/:video_id/comments/:comment_id/downvotes` - downvote a comment
+ `DELETE /api/videos/:video_id/comments/:comment_id/downvotes` - remove downvote from comment