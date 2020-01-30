# Mongoose Schema

## `inmate`

|column name | data type | details|
| -- | -- | -- |
| `id` | Number | required: true |
| `name` | String | required: true |
| `dob` | String | required: true |
| `gender` | String | required: true |
| `orientation` | String | required: true |
| `location` | String | required: true |
| `about` | String | required: true |
| `interests`| Array | required: true | 
| `goals`| String | required: true | 
| `inc_date`| String | required: true | 
| `charges`| Array | required: true | 
| `timestamps`| Number | required: true | 

## `citizen`

|column name | data type | details|
| -- | -- | -- |
| `title` | string | not null |
| `description` | text | not null | 
| `price` | integer | not null |
| `host_id` | integer | not null, foreign key |
| `booking_id` | integer | not null, foreign key | 
| `user_id` | integer | optional, foreign key |
| `status` | string | optional |
|`lat`| string | not null|
| `long`| string | not null | 

* a `listing` belongs_to a `host`
* a `listing` has_many `photos`
* a `listing` has_many `bookings`
- make booking belongs_to user 


## `messages`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `host_id` | integer | not null, foreign key |
| `user_id` | integer | not null, foreign key |
| `message ` | text | not null |

* a `message` belongs_to a `host`
* a `message` belongs_to a `user`

## `Bookings`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `date_range` | integer | not null |
| `listing_id` | string | not null, foreign key |  

* a `booking` belongs_to a listing