# Schema

# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  | 
| `last_name`       | string    | not null                  |     
| `birthdate`       | date      | not null                  |  
| `gender`          | string    |                           |       
| `password_digest` | string    | not null                  |
| `profile_pic_url` | string    | not null                  |
| `banner_pic_url`  | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    |                           |
| `hometown`        | string    |                           |
| `current_city`    | string    |                           |
| `bio`             | string    |                           |
| `session_token`   | string    |                           |
| `accepted_friends`| array     |                           |
| `pending_friends` | array     |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `posts`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `receiver_id`        | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ `receiver_id` references `users`
+ index on `author_id`

## `comments`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `post_id`            | integer   | not null, indexed, foreign key |
| `parent_id`          | integer   | foreign key                    |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ `post_id` references `posts`
+ `parent_id` references `comments`
+ index on `author_id`
  
## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `likeable_id`     | integer   | not null, indexed, foreign key |  
| `likeable_type`   | string    | not null, indexed              |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `likeable_id` references `posts` and `comments`
+ index on `:user_id`
+ index on `[:likeable_id, :likeable_type]`

## `friendships`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `receiver_id`     | integer   | not null, indexed, foreign key |
| `friending_id`    | integer   | not null, indexed, foreign key |  
| `status`          | string    | not null                       |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `receiver_id` references `users`
+ `friending_id` references `users`
+ index on '[:receiver_id, :friending_id]`
+ `status` is either "pending," "accepted," or "rejected"