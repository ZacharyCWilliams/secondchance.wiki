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
| `conversation_id`| Number | required: true | 
| `charges`| Array | required: true | 
| `timestamps`| Number | required: true | 

* an `inmate` has_many `conversations`

## `citizen`

|column name | data type | details|
| -- | -- | -- |
| `id` | Number | required: true |
| `name` | String | required: true |
| `gender` | String | required: true | 
| `dob` | String | required: true |
| `location` | String | required: true |
| `conversation_id`| Number | required: true | 
| `timestamps`| Number | required: true | 

* a `citizen` has_many `conversations`

----------------------

Subject to change:

## `conversation`

|column name | data type | details|
| -- | -- | -- |
| `id` | Number | required: true |
| `inmate_id` | Number | required: true |
| `citizen_id` | Number | required: true |
| `messages ` | Array (of `message` objects) | required: true |

* `conversation` belongs_to an `inmate`
* `conversation` belongs_to a `citizen`
* `conversation` has_many `messages`

## `message`

|column name | data type | details|
| -- | -- | -- |
| `id` | Number | required: true |
| `conversation_id` | Number | required: true |
| `content ` | String | required: true |

* `message` belongs_to a `conversation`