# Schema

## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique

## `shops`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `      | string    | not null, indexed, unique
`owner_id` | integer    | not null, indexed, unique

## `reviews`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`rating  `      | integer    | not null, 
`body` | text    | not null
`product_id`   | integer    | not null, indexed, unique
​​`user_id`   | integer    | not null, indexed, unique

## `products`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`title  `      | string    | not null 
`price  `      | integer    | not null 
`description` | text    | not null
`category_id`   | integer    | not null, indexed, unique
​​`shop_id`   | integer    | not null, indexed, unique

## `favorites`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`favoriteable_type`      | string    | not null, indexed
`favoriteable_id`      | integer    | not null, indexed

## `categories`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name`      | string    | not null, indexed

## `cart_items`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`product_id`      | integer    | not null, indexed
​`quantity`      | integer    | not null



​