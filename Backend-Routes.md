# HTML
* `GET /` - `StaticPagesController#root`

# API Endpoints

### `users`
* `GET /api/users/:id` - renders the user show page in JSON with all information about the user's profile(Boards/Pins/follower/following)
* `POST /api/users` - create a new user / sign up
* `PATCH /api/users/:id` - edit current user's profile

### `session`
* `POST /api/session` - create a new session (login)
* `DELETE /api/session` - delete current session (logout)

### `boards`
* `GET /api/boards/:id` - renders the board, showing all pins associate with the current board
* `POST /api/boards` - create a new board
* `PATCH /api/boards/:id` - update/edit current board if current user is the owner
* `DELETE /api/boards/:id` - remove current board if current user is the owner

### `pins`
* `GET /api/pins/:id` - renders the pin, showing image, url, comments associated with the pin
* `POST /api/pins` - create a new pin
* `PATCH /api/pins/:id` - update/edit current pin if current user is the owner
* `DELETE /api/pins/:id` - remove current pin if current user is the owner

### `comments`
* `POST /api/comments` - create a new comment
* `DELETE /api/comments/:id` - remove comment if current user is the owner of the comment or pin
