* `GET /` `StaticPagesController#root`

## API Endpoints

### `Users`

* `GET /api/users` - signs in a user
* `POST /api/user` - signs up a user
* `PATCH/api/user` - edit a user's info

### `Bookings`

* `GET /api/user_id/bookings` - returns the reservations of a user
* `GET /api/user_id/bookings/:booking_id` - returns the specific reservations of a user
* `POST /api/bookings` - creates a reservation
* `DELETE /api/user_id/bookings/:booking_id` - delete specific reservations of a user

### `Session`

* `POST /api/session` - logs in a user
* `DELETE /api/session` - logs out a user

### `Locations`

* `GET /api/locations` - gets all camping locations
* `GET /api/locations/:id` - gets a specific camping location
* `POST /api/host/id/locations` - a user can create a camping location
* `PATCH /api/host/id/locations/:id` - a user can edit a camping location they're hosting
* `DELETE /api/host/id/locations/:id` - a user can delete a camping location they're hosting

### `Reviews`

* `GET /api/locations/:id/reviews` - logs in a user
* `POST /api/user_id/locations/:location_id/reviews` - a user can create a review
* `PATCH /api/user_id/locations/:location_id/reviews` - a user can update their review
* `DELETE /api/user_id/locations/:location_id/reviews` - a user can delete their review

