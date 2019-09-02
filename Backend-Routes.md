## HTML
+ `GET static_pages#root` - the root page of Etsy

## API Endpoints

### users
+ `GET /api/users` -  return all user info for the current user
+ `POST /api/users` - sign up
+ `PATCH /api/users` - update the user info

### session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### products
+ `GET /api/products` - return all products
+ `GET /api/products/:id` - return product

### cart_items
+ `GET /api/cart_items` - return all items in cart
+ `POST /api/cart_items` - add item to cart
+ `PATCH /api/cart_items/:id` - update item in cart
+ `DELETE /api/cart_items/:id` - remove item from cart

### categories
+ `GET /api/categories/:id` - return products filtered by category

### reviews
+ `POST /api/reviews` - add a review
+ `GET /api/reviews/:id` - show all reviews for a specific product

### shops
+ `POST /api/shops` - add a new shop
+ `GET /api/shops/:id` - return all products sold by the shop

### favorites
+ `GET /api/favorites/:userId` - return all favorited items by the user
+ `POST /api/favorites` - add a favorite