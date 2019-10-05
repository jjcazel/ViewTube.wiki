## HTML
* `GET/` `StaticPagesController#root`

## API Endpoints
### sessions_controller
* `/api/session POST`
  * login in an existing user
* `/api/session DELETE`
  * logout the current user

### users_controller
* `/api/users POST`
  * sign up a new user
* `/api/users/:id GET`
  * display info on the current user (?)

### videos_controller
* `/api/videos POST`
  * create a new video in current user's acct.
* `/api/videos/:id DELETE`
  * delete the video with this id
* `/api/videos GET`
  * show all videos info for the index page
* `/api/videos/:id GET`
  * show one specific video

### comments_controller
* `/api/videos/:id/comments POST`
  * create a comment on the current video with current user
* `/api/comments/:id DELETE`
  * delete the current comment
* (bonus) `/api/comments/:id POST`
  * create a comment under another comment

### likes_controller
* `/api/videos/:id/like POST`
  * add a like or dislike to a video
* `/api/videos/:id/like DELETE`
  * delete the current like or dilike

**PLUS BONUSES...**
`views, likes, subscriptions`

