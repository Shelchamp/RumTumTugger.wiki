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

![](https://s33.postimg.cc/70kpl2933/Post_Index_Post_Index_Item.png)
    
    * `PostShowContainer` + `PostShow`
    * Route: `/#/post/:postId`

![](https://s33.postimg.cc/9552m785r/Post_Show.png)

    * `PostFormContainer` + `PostForm`
    * Route: `/#/post/new`

# Session
* `SessionFormContainer` + `SessionForm`
Route: `/#/login` and `/#/signup`

![](https://s33.postimg.cc/69rzfojov/Logout.png)



