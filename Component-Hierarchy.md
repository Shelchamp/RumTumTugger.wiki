# Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`

# Posts
* `PostIndexContainer` + `PostIndex`
  * Route: `/#/dashboard`
  * State: `users`, `posts`
  * Components
    * `PostIndexItem`
    * State: `users[:id]`, `posts[:id]`
    
    * `PostShowContainer` + `PostShow`
    * Route: `/#/post/:postId`

    * `PostFormContainer` + `PostForm`
    * Route: `/#/post/new`

# Session
* `SessionFormContainer` + `SessionForm`
Route: `/#/login` and `/#/signup`

