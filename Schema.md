# Individual Tables
## `users`

| **Column Name**   | **Type** | **Details**                       |
|-------------------|----------|-----------------------------------|
| `user_name`       | string   |                                   |
| `password_digest` | string   |                                   |
| `session_token`   | string   |                                   |
| `id`              | integer  |                                   |
| `library_id`      | integer  | Links to a library db             |
| `follows_id`      | integer  | Links to another user. allow null |


## `pictures` 

| **Column Name** | **Type** | **Details** |
|-----------------|----------|-------------|
| `id`            | integer  |             |
| `link`          | string   |             |
| `views`         | integer  |             |
| `category`      | string   |             |

## `follows`

# Joins Tables
##
