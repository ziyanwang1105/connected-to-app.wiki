# HTML 

* GET / - StaticPagesController#FrontendIndex

# API endpoints

## users
* GET /api/users - returns the user information, connections, posting from user, user education, professional experience
* POST /api/users - sign up

## session
* GET /api/session - restore session
* POST /api/session - log in
* DELETE /api/session - log out

## posts
* GET /api/posts- returns all posts
* GET /api/posts/:id - returns post
* POST /api/posts- creates a post
* PATCH /api/posts/:id - edit a post
* DELETE /api/posts/:id - remove a post

## education
* POST /api/education- add an education in profile
* DELETE /api/education/:id - delete an education in profile

# professional experience
* POST /api/experience- add a professional experience in profile
* DELETE /api/experience/:id - delete a professional experience in profile

# connection
* POST /api/connection- create a connection with other user
* DELETE /api/connection/:id - delete a connection with other user