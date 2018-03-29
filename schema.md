## Users

***
* id: integer, not null, primary key
* username: string, not null, indexed, unique 
* email: string, not null, indexed, unique 
* password_digest: string, not null
* session_token: string, not null, indexed, unique 
* create_at: date time, not null
* create_at: date time, not null
* updated_at: date

## Restaurants

***

* id: integer, not null, primary key
* name: string, not null, indexed, unique 
* street_address: string, not null, indexed, unique
* state: string, not null, indexed, unique
* city: string, not null, indexed, unique
* num_seats: integers, not_null 
* hours_op:
* create_at: date time, not null
* create_at: date time, not null
* updated_at: date

## Favorites 

***
* id: integer, not null, primary key
* user_id: integer, not null, indexed, foreign key
* restaurant_id: integer, not null, indexed, foreign key