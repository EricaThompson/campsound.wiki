## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - sign up
* `GET /api/users` - returns associated user information of displayed item and for the User Search feature
* `GET /api/users/:id` -  returns specific user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `items`
* `GET /api/items` - return relevant items (filtered by data/params)
* `GET /api/itesms/:id` - return an item
* `POST /api/items` - add an item
* `PATCH /api/items/:id` - edit an item
* `DELETE /api/items/:id` - remove an item