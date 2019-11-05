# Individual Tables
## `users`

| **Column Name**      | **Type** | **Details**                        |
|----------------------|----------|------------------------------------|
| `id`                 | integer  | primary key, indexed, not null     |
| `user_name`          | string   | not null                           |
| `password_digest`    | string   | not null                           |
| `session_token`      | string   | not null, unique                   |
| `library_id`         | integer  | foreign_key, indexed               |
| `follows_id`         | integer  | foreign_key, indexed               |
| `first_name`         | string   | not null                           |
| `last_name`          | string   | not null                           |
| `location_City`      | string   |                                    |
| `location_Country`   | string   |                                    |
| `About`              | text     |                                    |
| `website`            | string   |                                    |
| `instagram_Username` | string   |                                    |
| `facebook_address`   | string   |                                    |
| `Twitter`            | string   |                                    |

  * `library_id` references **`library`** or **gallery** db on id
  * `follows_id` references **`users`** on id (may turn into a separate table later)

## `pictures` 

| **Column Name** | **Type** | **Details**                      |
|-----------------|----------|----------------------------------|
| `id`            | integer  | indexed, not null                |
| `link`          | string   |                                  |
| `views`         | integer  | not null, default 0              |
| `category`      | string   |                                  |
| `gallery_id`    | integer  | foreign_key, indexed, not null   |
| `rating`        | integer  | not null, default 0              |

## `category`

| **Column Name** | **Type**  | **Details**                    |
|-----------------|-----------|--------------------------------|
| `id`            | `integer` | primary key, indexed, not null |
| `category`      | `string`  |                                |


# Joins Tables

## `follows`: linking `users` and `followers` 
| **Column Name** | **Type**  | **Details**                    |
|-----------------|-----------|--------------------------------|
| `id`            | `integer` | primary key, indexed, not null |
| `user_id`       | `integer` | foreign key, indexed, not null |
| `follows_id`    | `integer` | foreign key, indexed, not null |

  * `user_id` references **`users`**. 
  * `follows_id` references **`users`**. 

## `photo_categories`: linking `pictures` and `categories`
| **Column Name** | **Type**  | **Details**                    |
|-----------------|-----------|--------------------------------|
| `id`            | `integer` | primary key, indexed, not null |
| `category_id`   | `integer` | foreign_key, indexed           |
| `photo_id`      | `integer` | foreign_key, indexed           |

  * `category_id` references **`categories`**
  * `photo_id` references **`pictures`**

A table linking users to photo id.
A table linking photo_id to gallery_id and user_id. (Both ids so a gallery can be unique). 