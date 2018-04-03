# Database Schema 

## `user` 
| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
|`id`      | integer| not null, primary key |
|`username`      | string| not null, indexed, unique |
|`email`      | string| not null, indexed, unique |
|`img_url`      | string| optional |
|`password_digest`      | string| not null |
|`session_token`     | string| not null, indexed, unique |
|`created_at`     | date time| not null |
|`updated_at`     | date time| not null |
* index on `username, unique: true`
* index on `email, unique true`
* index on `session_token, unique: true`

## `restaurants`
| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
|`id`      | integer| not null, primary key |
|`name`      | string| not null, indexed, unique |
|`street_address`      | string| not null, indexed, unique |
|`city`     | string| not null, indexed |
|`state`      | string| not null, indexed |
|`zip_code`      | integer| not null |
|`num_seats`     | integer| not null |
|`cuisine`     | ENUM | not null |
|`img_url`     | string | optional, array |
|`phone_number`      | string| not null |
|`created_at`     | date time| not null |
|`updated_at`     | date time| not null |
* index on `name, unique: true`
* index on `street_address, unique: true`
* cuisine enum ('American', 'Italian', 'Steakhouse', 'Seafood', 'French', 'Indian', 'Mexican', 'Japanese', 'Chinese', 'Greek/Mediterranean', 'Thai', 'Vietnamese') 

## `reservations`
| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
|`id`      | integer| not null, primary key |
|`user_id`      | integer| not null, indexed, foreign key|
|`restaurant_id`      | integer| not null, indexed, foreign key |
|`date time`     | date time| not null |
|`num_guests`      | integer | not null |
|`created_at`     | date time| not null |
|`updated_at`     | date time| not null |
* `user_id` references `users`
* `restaurant_id` references `restaurants`
* index on `[:user_id, :restaurant_id], unique: true`
* index on `:user_id, unique: true`

## `reviews`
| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
|`id`      | integer| not null, primary key |
|`author_id`      | integer| not null, indexed, foreign key|
|`restaurant_id`      | integer| not null, indexed, foreign key |
|`body`      | string | not null |
|`food`      | integer | not null |
|`service`      | integer | not null |
|`ambience`      | integer | not null |
|`value`      | integer | not null |
|`created_at`     | date time| not null |
|`updated_at`     | date time| not null |
* `author_id` references `users`
* `restaurant_id` references `restaurants`
* index on `[:user_id, :restaurant_id], unique: true`
* index on `:user_id, unique: true`


## `favorites`
| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
|`id`      | integer| not null, primary key |
|`user_id`      | integer| not null, indexed, foreign key|
|`restaurant_id`      | integer| not null, indexed, foreign key |
|`created_at`     | date time| not null |
|`updated_at`     | date time| not null |
* `user_id` references `users`
* `restaurant_id` references `restaurants`
* index on `[:user_id, :restaurant_id], unique: true`
* index on `:user_id, unique: true`
