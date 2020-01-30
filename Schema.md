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

* an `inmate` has_many `messages`

## `citizen`

|column name | data type | details|
| -- | -- | -- |
| `id` | Number | required: true |
| `name` | String | required: true |
| `gender` | String | required: true | 
| `dob` | String | required: true |
| `location` | String | required: true |

* a `citizen` has_many `messages`

----------------------

Subject to change:

## `messages`

|column name | data type | details|
| -- | -- | -- |
| `id` | Number | required: true |
| `inmate_id` | Number | required: true |
| `citizen_id` | Number | required: true |
| `content ` | String | required: true |

* `messages` belongs_to an `inmate`
* `messages` belongs_to a `citizen`