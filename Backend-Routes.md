(currently in progress)


# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns user information
* `POST /api/users` - sign up

### `bartenders` 
* `POST /api/bartenders/`
* `GET /api/bartenders/`

### `session`
* `POST /api/session`  - log in
* `DELETE /api/session` - log out


### `orders`
* `DELETE /api/orders/:id` - delete order
