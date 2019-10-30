# Individual Tables
## `users_main`

| **Column Name**   | **Type** | **Details**                       |
|-------------------|----------|-----------------------------------|
| `user_name`       | string   |                                   |
| `password_digest` | string   |                                   |
| `session_token`   | string   |                                   |
| `id`              | integer  |                                   |
| `library_id`      | integer  | Links to a library db             |
| `follows_id`      | integer  | Links to another user. allow null |

## `users_misc`

| **Column Name**      | **Type** | **Details** |
|----------------------|----------|-------------|
| `id`                 |          |             |
| `user_id`            |          |             |
| `first_name`         | string   |             |
| `last_name`          | string   |             |
| `location_City`      | string   |             |
| `location_Country`   | string   |             |
| `About`              |          |             |
| `website`            | string   |             |
| `instagram_Username` | string   |             |
| `facebook_address`   | string   |             |
| `Twitter`            | string   |             |

  * Separately because this is used only for profiles


## `pictures` 

| **Column Name** | **Type** | **Details** |
|-----------------|----------|-------------|
| `id`            | integer  |             |
| `link`          | string   |             |
| `views`         | integer  |             |
| `category`      | string   |             |
| `gallery_id     | integer  |             |
| `rating`        | integer  |             |

## `follows`

# Joins Tables
##
TODO:  Fill in column details, then review and plan associations