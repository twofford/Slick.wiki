# HTML
* `GET / StaticPagesController#Root`

# API Endpoints
## users
* `POST /api/users/` - sign up
* `GET /api/users/:id/` - show user information
## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## messages
* `GET api/messages` - fetch relevant messages, filtered by `params`
* `GET api/messages/:id` - fetch a single message
* `POST api/messages` - create a message
* `PATCH api/messages` - edit a message
* `DELETE api/messages/:id` - delete a message
## channels
* `GET api/channels/` - show relevant channels, filtered by `params`
* `GET api/channels/:id` - show a channel
* `POST api/channels/` - create a channel
* `PATCH api/channels/:id` - edit a channel
* `DELETE api/channels/:id` - delete a channel