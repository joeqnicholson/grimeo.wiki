
### users
* GET /api/users/:id - returns a specific user 
* POST /api/users - sign up

### session
* POST /api/session - log in
* DELETE /api/session - log out

### videos
* GET /api/videos - returns relevant videos
* GET /api/videos/:id - returns a specific video
* POST /api/videos - creates a new video
* PATCH /api/videos/:id - edit a video
* DELETE /api/videos/:id - remove a video

### comments
* GET /api/videos/:video_id/comments- view comments

* POST /api/videos/:video_id/comments- make a comment

* PATCH /api/videos/:video_id/comments - edit a comment

* DELETE /api/videos/:video_id/comments- delete a comment

### likes
* POST /api/likes - like a video

* DELETE /api/videos/:video_id/likes - unlike a video


