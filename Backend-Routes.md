# `Backend Routes`

## `HTML`
+ ```GET / - StaticPagesController#FrontendIndex```

## `API Endpoints`

### `Users`
+ ```POST /api/users``` - Creates a new user
+ ```GET /api/users/:id``` - Gets one user based on their ID

### `Sessions`
+ ```POST /api/session``` - Logs a user in
+ ```DELETE /api/session``` - Logs a user out
+ ```GET /api/session``` - Keeps a user logged in

### `Posts`
+ ```POST /api/posts``` - Creates a post
+ ```DELETE /api/posts/:id``` - Deletes a post
+ ```PATCH /api/posts/:id```- Edits a post
+ ```GET /api/posts``` - Returns all the posts after it's been filtered by data/params
+ ```GET /api/posts/:id``` - Returns a post after it's been filtered by data/params

### `Comments`
+ ```POST /api/comments``` - Creates a comment
+ ```DELETE /api/comments/:id``` - Deletes a comment
+ ```PATCH /api/comments/:id``` - Edits a comment

### `Friending`
+ ```POST /api/friends``` - Creates a friend connection between two users
+ ```DELETE /api/friends/:id``` - Deletes a friend connection between two users

