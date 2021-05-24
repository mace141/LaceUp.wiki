<backend routes placeholder>

## `Users`
* `GET /users/:user_id` - show user page
* `POST /users` - create account
* `PATCH /users/:user_id` - update account info
* `DELETE /users/:user_id` - delete existing user

## `Session`
* `POST /login` - login functionality

## `Connections`
N/A

## `Events`
* `GET /events` || `GET /explore` - show all events
* `GET /events/:event_id` - show specific event by id.
* `POST /events` - create new event
* `PATCH /events/:event_id` - update existing event
* `DELETE /events/:event_id`- delete existing event

## `Explore`
* `GET /explore` - see above

## `Parks`
* `GET /parks` - show all parks
* `GET /parks/:park_id` - show specific park by id

## Teams
* `GET /teams` - show all teams, may not be necessary
* `GET /teams/:team_id` - show specific team by id.
* `POST /teams` - create new team
* `PATCH /teams/:team_id` - update existing team
* `DELETE /teams/:team_id`- delete existing team

## `Posts`
* `GET /posts` - show all posts (for a specific event/team)
* `GET /posts/:post)ud` - show specific post by id, may not be necessary
* `POST /posts` - create new post (within specific event, etc.)
* `PATCH /posts/:post_id` - update existing post
* `DELETE /teams/:post_id`- delete existing post


