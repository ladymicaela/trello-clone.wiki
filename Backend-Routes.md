# HTML
* `GET /` `StaticPagesController#root`
# API Endpoints
### `users`
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `boards`
* `GET /api/boards` - return relevant boards
* `GET /api/boards/:id` - returns board
* `POST /api/boards` - creates a board
* `PATCH /api/boards/:id` - edit a board
* `DELETE /api/boards/:id` - remove a board
### `lists`
* `GET /api/lists` - return relevant lists (filtered by `data / params`)
* `GET /api/lists/:id` - returns list
* `POST /api/lists` - creates a list
* `PATCH /api/lists/:id` - edit a list
* `DELETE /api/lists/:id` - remove a list
### `cards`
* `GET /api/cards` - return relevant cards (filtered by `data / params`)
* `GET /api/cards/:id` - returns card
* `POST /api/cards` - creates a card
* `PATCH /api/cards/:id` - edit a card
* `DELETE /api/cards/:id` - remove a card