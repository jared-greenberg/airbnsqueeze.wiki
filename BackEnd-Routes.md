# Back End Routes
## HTML
- `GET /  StaticPagesController#root`
## API Endpoints
### `users`  
- `GET /api/users/:id` - reference names/info for hosts/reviewers/current user  
- `POST /api/users` - when a user signs up  
### `session`  
- `POST /api/session` - when already created user signs in  
- `DELETE /api/session` - when user logs out  
### `listings`
- `GET /api/listings` - a collection of listings, filtered by search  
- `GET /api/listings/:id` - individual listing page (will also retrieve associated reviews)
### `bookings`  
- `POST /api/listings/:listing_id/bookings` - make a booking from the listing page  
- `GET /api/users/:user_id/bookings` - obtain info about all of the bookings from current user
- `DELETE /api/bookings/:id` - user can delete/cancel an upcoming booking
### `reviews`
- `POST /api/bookings/:booking_id/reviews` - user can add a review from their past bookings page
- `GET /api/reviews/:id` - review will be fetched directly for editing purposes
- `PATCH /api/bookings/:booking_id/reviews/:id` - reviews can be edited
- `DELETE /api/reviews/:id` - user can remove their review  
- the "index" of reviews per listing is fetched along with the listing show action



