## users

| column name | data type | details |
|----------|:-------------:|------:|
| id | integer | not null, primary key |
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## product listing

| column name | data type | details |
|----------|:-------------:|------:|
| id | integer | not null, primary key |
| product_name | string | not null |
| seller_id | integer | not null, indexed, unique |
| product_pic | string | optional |
| price | integer | not null |
| description | string | not null|
| created_at | datetime | not null |
| updated_at | datetime | not null |


## shopping cart

| column name | data type | details |
|----------|:-------------:|------:|
| id | integer | not null, primary key |
| user_id | integer | not null, indexed, unique |
| total | integer | not null |

## comments/reviews

| column name | data type | details |
|----------|:-------------:|------:|
| id | integer | not null, primary key |
| user_id | integer | not null, indexed, unique |
| review | integer | not null |
| comment | string | optional |