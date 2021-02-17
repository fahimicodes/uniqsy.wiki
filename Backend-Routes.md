## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - sign up 

### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `products`
* `GET /api/products` - returns products  
* `GET /api/products/:id` - returns product and also for the search feature


### `cart_items`
* `GET /api/cart_items` - returns all items in the cart
* `POST /api/cart_items` - adds item to cart
* `DELETE /api/cart_items/:id` - removes item

### `reviews`
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edits a review
* `DELETE /api/reviews/:id` - removes a review
