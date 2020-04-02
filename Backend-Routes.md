# HTML
* `GET / StaticPagesController#Root`

# API Endpoints
## users
* `POST /api/users/` - sign up
## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## messages
* `GET api/messages` - fetch relevant messages, filtered by `params`
* `GET api/messages/:id` - fetch a single message
* `POST api/messages` - create a new message
* `PATCH api/messages` - edit a message
* `DELETE api/messages/:id` - delete a message