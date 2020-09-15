## users

| column name | data type | details |
|----------|:-------------:|:------|
| id | integer | not null, primary key |
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## product listing

| column name | data type | details |
|----------|:-------------:|:------|
| id | integer | not null, primary key |
| product_name | string | not null |
| seller_id | integer | not null, indexed, foreign key |
| cart_id | integer | optional, foreign key |
| product_pic | string | optional |
| price | integer | not null |
| description | string | not null|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on seller_id
* seller_id references users
* cart_id references shopping cart


## shopping cart

| column name | data type | details |
|----------|:-------------:|:------|
| id | integer | not null, primary key |
| shopper_id | integer | not null, indexed, unique, foreign key |
| total | integer | not null |

* shopper_id references users 
 
## comments/ratings

| column name | data type | details |
|----------|:-------------:|:------|
| id | integer | not null, primary key |
| author_id | integer | not null, indexed, foreign key |
| product_id | integer | not null, indexed, foreign key |
| rating | integer | not null |
| comment | string | optional |

* author_id references users
* product_id references product listing
* index on [:product_id, :author_id], unique: true