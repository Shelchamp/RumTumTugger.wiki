## Frontend Routes

* /login
* /signup
* /feed - feed / dash
* /users/:userId - user page
* /posts/new - create post
* /posts/:postsId - show a specific post
* /posts/:postsId/edit - edit a post

## Backend Routes

users

* GET /api/users - gets user from search
* POST /api/users - sign up

posts

* GET /api/posts - finds relevant posts
* GET /api/posts/:id - finds specific post
* POST /api/posts - creates a post
* PATCH /api/posts/:id - edit a post
* DELETE /api/posts/:id - delete a post

likes
* POST /api/likes - like a post
* DELETE /api/likes/:id - unlike a post

tags
* GET /api/tags - finds posts with a specific tag