# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns the user information
* `POST /api/users` - sign up

### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### businesses
* `GET /api/businesses` - returns relevant businesses (filtered by data/params)
* `GET /api/businesses/:id` - returns specific business information
* `POST /api/businesses` - creates a business
* `PATCH /api/businesses/:id` - edit a business 
* `DELETE /api/businesses/:id` - remove a business 

### reviews
* `GET /api/businesses/:business_id/reviews` - returns relevant reviews for a business
* `POST /api/businesses/:business_id/reviews` - creates a review
* `PATCH /api/businesses/:business_id/reviews/:review_id` - edit a review
* `DELETE /api/businesses/:business_id/reviews/:review_id` - deletes a review



