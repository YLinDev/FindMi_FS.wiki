# Postgres Database Schema
## `users`

| **Column Name**  | **Data Type** | **Details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary_key     |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `create_at`       | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* has_many :listings
* has_many :favorites

## `listings`

| **Column Name**   | **Data Type** | **Details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | bigint        | not null, primary_key          |
| `price`           | float         | not null                       |
| `bedrooms`        | integer       | not null                       |
| `bathrooms`       | integer       | not null                       |
| `sqft`            | integer       | not null                       |
| `address`         | string        | not null                       |
| `listing_type`    | string        | not null                       |
| `year_built`      | string        | not null                       |
| `description`     | text          | not null                       |
| `condo`           | boolean       | not null                       |
| `air_cond`        | string        | not null                       |
| `parking`         | string        | not null                       |
| `monthly_hoa_fee` | float         | not null                       |
| `price_per_sqft`      | integer       | not null                       |
| `overview`        | string        | not null                       |
| `views`           | integer       | not null                       |
| `saves`           | integer       | not null                       |
| `owner_id`        | integer       | not null, indexed, foreign_key |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

* `owner_id` === `user.id`
* index on `owner_id`
* `belongs_to :owner`

## `favorites`

| **Column Name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary_key          |
| `saver_id`      | bigint        | not null, indexed, foreign_key |
| `listing_id`    | bigint        | not null, indexed, foreign_key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `saver_id` === `user.id`
* `listing_id` === `listing.id`
* index on `[saver_id, listing_id], unique: true`
* `belongs_to :owner`
* `belongs_to :listing`
