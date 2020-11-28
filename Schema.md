# Schema
- Database implemented with Rails and PostgreSQL
***
### `users`
| **column** | **data-type**  | **details** |
|---|---|---|
| `id` | integer | not null, primary key|
| `email` | string | not null, unique(index)  |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `password_digest`  | string  |  not null  |
| `session_token`  | string  | not null, unique(index) |
| `first_name` | string | not null |
| `last_name` | string | not null |
|`created_at`| datetime | not null |
|`updated_at`| datetime | not null |


***

### `listings`
| **column** | **data-type**  | **details** |
|---|---|---|
| `id`  | integer | not null, primary key  |
| `owner_id`  | integer  | not null, foreign key(index)  |
| `address`  | string  | not null  |
| `city` | string | not null |
| `latitude` | float | not null |
| `longitude` | float | not null |
| `title` | string | not null |
| `description` | text | not null |
| `capacity` | integer | not null, >= 1|
| `price` | float | not null|
|`created_at`| datetime | not null |
|`updated_at`| datetime | not null |

_Associations_:
- belongs_to `owner` (foreign key `owner_id` to users)
- has_many `reviews` (through `bookings` source `review`)
- has_many `bookings` (foreign key `listing_id` to bookings)
- has_many_attached `photos` (via Active Storage)

***

### `bookings`
| **column** | **data-type**  | **details** |
|---|---|---|
| `id`  | integer | primary key  |
| `listing_id`  | integer | not null, foreign key(index)  |
| `renter_id` | integer | not null, foreign key(index) |
| `start_date`  | date | not null  |
| `end_date` | date | not null |
| `num_guests` | integer | not null, >= 1 |
| `total_cost` | float | not null |
| `status` | boolean | not null, default(false) |
|`created_at`| datetime | not null |
|`updated_at`| datetime | not null |

_Associations_:
- belongs_to `listing` (foreign key `listing_id` to listings)
- belongs_to `renter` (foreign key `renter_id` to users)
- has_many `review` (foreign key `booking_id` to reviews) 
- has_one `host` (through `listing`, source `owner`)


***

### `reviews`
| **column** | **data-type**  | **details** |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `booking_id` | integer | not null, foreign key(index), unique scope of `author_id` |
| `author_id` | integer | not null, foreign key(index)|
| `body` | text | not null |
| `rating` | integer | not null |
|`created_at`| datetime | not null |
|`updated_at`| datetime | not null |

_Associations_:
- belongs_to `booking` (foreign key `booking_id` to bookings)
- belongs_to `author` (foreign key `author_id` to users)
- has_one `listing` (through `booking`, source `listing`)
***
