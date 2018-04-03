# Routes 
## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints 
**`users`**
* `GET /api/users/:id` (user profile)
* `POST /api/users` (sign in)

**`session`**
* `POST /api/session` (log in)
* `DELETE /api/session` (sign out)

**`restaurants`**
* `GET /api/restaurants` (returns restaurants)
* `GET /api/restaurants/:id` (returns a restaurant)
* `POST /api/restaurants` (create a restaurant)
* `PATCH /api/restaurants/:id` (edit a restaurant)
* `DELETE /api/restaurants/:id` (delete a restaurant)

**`search`**
* `GET /api/search/?phrase=<phrase_to_search>` (search database given search term)

**`reservations`**
* `POST /api/restaurants/:id/reservations` (create a reservation)
* `GET /api/restaurants/:id/reservations/:id` (returns a user reservation)
* `PATCH /api/reservations/:id` (edit a reservation)
* `DELETE /api/reservations/:id` (delete a reservation)

**`reviews`**
* `GET /api/reviews` (returns all reviews)
* `GET /api/reviews/:id` (returns a review)
* `GET /api/restaurants/:id/reviews` (returns a restaurant's reviews)
* `POST /api/restaurants/:id/reviews` (create a restaurant review)
* `PATCH /api/reviews/:id` (edit a review)
* `DELETE /api/reviews/:id` (delete a review)

**`favorites`**
* `GET /api/restaurants/:id/favorites` (returns a user's favorite restaurants)
* `POST /api/restaurants/:id/favorites` (favorite a restaurant)
* `DELETE /api/restaurants/:id/favorites` (remove a favorited restaurant)

## Frontend Routes 
* `/` (splash page)
* `/login`
* `/signup`
* `/users/:id` (user profile)
* `/restaurants/new` (create a restaurant)
* `/restaurants/:id` (show a restaurant)
* `/restaurants` (show all restaurants)
* `/users/:id/reservations (shows a users reservations)