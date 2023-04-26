# Backend Routes

## API Endpoints

### `users`
- `POST /api/users` - sign up

### `session`
- `GET /api/session` - restore session
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `listings`
- `GET /api/listings` - returns listings
- `GET /api/listings/:id` - returns a listing

### `reservations`
- `GET /api/reservations` - return reservations
- `GET /api/reservations/:id` - return a reservation
- `POST /api/reservations` - creates a reservation
- `PATCH /api/reservations/:id` - edit a reservation
- `DELETE /api/reservations/:id` - delete a reservation

### `locations`
- `GET /api/locations` - return locations

### `reviews`
- `GET /api/reviews` - return reviews
- `GET /api/reviews/:id` - return review
- `POST /api/reviews` - creates a review
- `PATCH /api/reviews/:id` - edit a review
- `DELETE /api/reviews/:id` - delete a review