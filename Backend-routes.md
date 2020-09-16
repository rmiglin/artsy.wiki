# HTML
* GET / StaticPagesController#root

***

# API Endpoints

***

# users
* POST /api/users - sign up

# session
* POST /api/session - log in
* DELETE /api/session - log out

# products
* GET /api/store - returns the product listings alongside the Product Search feature
* GET /api/store/:product_id - returns individual product
* POST /api/store/products - creates a product listing
* PATCH /api/store/:product_id - edit a product 
* DELETE /api/store/:product_id - remove a product

# comments
* POST /api/store/:product_id/comments - creates a comment
* PATCH /apit/store/:product_id/:comment_id - edits a comment
* DELETE /api/sotre/:product_id/:comment_id - deletes a comment

# cart
* GET /api/cart/:user_id - returns cart with items
* PATCH /api/car/:user_id - edits cart




