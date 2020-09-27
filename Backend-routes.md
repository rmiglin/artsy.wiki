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

# reviews
* GET /api/products/:product_id/comments - see product comments
* POST /api/products/:product_id/comments - creates a comment
* PATCH /api/comments/:comment_id - edits a comment
* DELETE /api/comments/:comment_id - deletes a comment

# cart
* GET /api/carts/:shopper_id - returns items in cart
* PATCH /api/carts/:shopper_id - edits cart