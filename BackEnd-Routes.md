# Back End Routes
## HTML
- `GET /  StaticPagesController#root`
## API Endpoints
### `users`  
- `GET /api/users` - reference names/info for hosts/reviewers/current user  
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
### `reviews`
- `POST /api/listings/:listing_id/reviews` - make a review on the listing page  
- `DELETE /api/reviews/:id` - user can remove their review  
- the `GET` equivalent will be taken care by the `GET` for an individual listing



