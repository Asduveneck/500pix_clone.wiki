# Individual Tables
## `users_main`

| **Column Name**   | **Type** | **Details**                       |
|-------------------|----------|-----------------------------------|
| `user_name`       | string   | not null                          |
| `password_digest` | string   | not null                          |
| `session_token`   | string   | not null, unique                  |
| `id`              | integer  | indexed, not null                 |
| `library_id`      | integer  | indexed, not null                 |
| `follows_id`      | integer  | index                             |

  * `library_id` references **`library`** or **gallery** db on id
  * `follows_id` references **`users_main`** on id (may turn into a separate table later)

## `users_profile`

| **Column Name**      | **Type** | **Details** |
|----------------------|----------|-------------|
| `id`                 | integer  | indexed, not null     |
| `user_id`            | integer  | indexed, not null     |
| `first_name`         | string   | not null              |
| `last_name`          | string   | not null              |
| `location_City`      | string   |             |
| `location_Country`   | string   |             |
| `About`              | text     |             |
| `website`            | string   |             |
| `instagram_Username` | string   |             |
| `facebook_address`   | string   |             |
| `Twitter`            | string   |             |

  * Separately user table because this is used only for profiles
  * `user_id` references **`users_main`**. 


## `pictures` 

| **Column Name** | **Type** | **Details** |
|-----------------|----------|-------------|
| `id`            | integer  | indexed, not null            |
| `link`          | string   |                              |
| `views`         | integer  | not null, default 0          |
| `category`      | string   |                              |
| `gallery_id`    | integer  | indexed, not null            |
| `rating`        | integer  | not null, default 0          |

##  



# Joins Tables
##
A follows table may go here. Need to spend more time planning out all the picture features.
A table linking users to photo id.
A table linking photo_id to gallery_id and user_id. (Both ids so a gallery can be unique). 