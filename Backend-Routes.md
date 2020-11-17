## HTML
***
+  `GET / StaticPagesController#root` 
## API Endpoints
***
### users
* `GET /api/users/:id` - returns user profile and study stats, list of classes studying and classes created
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - update
***
### session
* `POST /api/session` - login
* `DELETE /api/session` - logout
### classes
* `GET /api/classes` - returns relevant classes filtered by creator_id
* `POST /api/classes` - create new class
* `DELETE /api/classes/:id` - remove a class
* `PATCH /api/classes/:id` - edit class
### decks
* `GET /api/classes/:class_id/decks` - returns relevant decks filtered by class_id
* `POST /api/classes/:class_id` - create new deck
* `DELETE /api/decks/:id` - remove a deck
* `PATCH /api/decks/:id` - edit deck
### cards
* `GET /api/decks/:deck_id/cards` - returns relevant cards filtered by deck_id
* `POST /api/decks/:deck_id/cards` - create new card
* `DELETE /api/cards/:id` - remove a card
* `PATCH /api/cards/:id` - edit card
### views
* `POST /api/cards/:card_id` - create a new view (logs interaction with each card)
