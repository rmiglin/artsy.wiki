# HTML
* GET / StaticPagesController#root

***

# API Endpoints

***

# users
* POST /api/users - sign up
* POST /api/:user_id/products - creates a product listing

# session
* POST /api/session - log in
* DELETE /api/session - log out

# products
* GET /api/products - returns the product listings alongside the Product Search feature
* GET /api/products/:product_id - returns individual product
* PATCH /api/products/:product_id - edit a product 
* DELETE /api/products/:product_id - remove a product

# comments
* POST /api/store/:product_id/comments - creates a comment
* PATCH /api/store/:comment_id - edits a comment
* DELETE /api/store/:comment_id - deletes a comment

# cart
* GET /api/cart/:user_id - returns cart with items
* PATCH /api/car/:user_id - edits cart




