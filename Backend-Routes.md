## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed products and reviews
* `POST /api/users` - sign up 

### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `products`
* `GET /api/products` - returns products  
* `GET /api/products/:id` - returns product and also for the search feature

### `carts`
* `GET /api/carts/:id` - returns a cart

### `cart_items`
* `POST /api/cart_items` - adds item to cart

### `reviews`
* `GET /api/reviews` - returns relevant reviews
* `GET /api/review/:id` - returns review
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - remove a review
