## Routes

### /
* `Navbar`
  * has nav components
    * search bar
    * login button (or profile pic)
    * home button(logo)
    * create a video (upload button)
  * always rendered at the top of page

* `Left sidebar`
  * can be toggled and rendered by user

* `Splash Page(index)`
  * a table view of trending videos

### /signin
* `sign in with email or click the demo login option`
* `must be an exact path`
* `cannot access this page when logged in`

### /login
* `login password form`
* `can only get here after entering a valid email address`
* `must be an exact path`

### /signup
* `create account form is rendered with a signin instead option`
* `there is a demo login option here too`
* `must be an exact path`

### /upload
* `this will allow a user to upload a video`
* `it replaces the main view when selected`

### /videos/:id
* `show streaming component replaces the main view`
* `right sidebar displays the indexed videos from index component`
* `video details are displayed below the streaming video`

### /user/:id page?

Components:
Navbar
* signin button or profile pic(image_url, if logged_in?) with a dropdown to logout
* search bar (bonus)
* logo button to video index page on left
Sidebar
* 
* 
* 
main view
* video index page
* 

