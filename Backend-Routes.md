## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed music release and for the User Search feature
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `follows`
* `POST /api/user/:user_id/follow` - follow a user
* `DELETE /api/user/:user_id/follow` - unfollow a user

### `releases`
* `GET /api/music` - returns relevant music (filtered by data/params)
* `GET /api/music/:id` - returns a music release
* `POST /api/music` - adds a music release
* `PATCH /api/music/:id` - edit a music release
* `DELETE /api/music/:id` - remove a music release

### `wishlist`
* `POST /api/music/:music_id/wish` - add release to wishlist
* `DELETE /api/music/:music_id/wish` - remove release from wishlist

### `purchases`
* `POST /api/music/:music_id/purchase` - add release to collection
* `DELETE /api/music/:music_id/purchase` - remove release from collection
