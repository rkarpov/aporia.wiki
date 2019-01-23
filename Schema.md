# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
  
## `Questions`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null                       |
| `question_id`        | integer   | not null, indexed, foreign key |
| `topic_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ `topic_id` references `topics`
+ index on `author_id`
+ index on `topic_id`
  
## `Answers`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `question_id`     | integer   | not null, indexed, foreign key |
| `body`            | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `question_id` references `questions`
+ index on `[:question_id, :user_id], unique: true`
+ index on `:user_id, unique: true`
  
## `Comments`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `answer_id`       | integer   | not null, indexed, foreign key |          
| `body`            | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `answer_id` references `answers`
+ index on `[:question_id, :user_id], unique: true`
+ index on `:user_id, unique: true`

## `Topics`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `description`     | string    | not null                       |  
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `question_id` references `questions`
+ index on `:question_id, unique: true`

## `Tags`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `description`     | string    | not null                       | 
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `Question Topics`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `question_id`     | integer   | not null, indexed, foreign key | 
| `topic_id`        | integer   | not null, indexed, foreign key | 

+ `question_id` references `questions`
+ `topic_id` references `topics`
+ index on `:question_id, unique: true`
+ index on `:topic_id, unique: true`

## `Tagged Questions`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `question_id`     | integer   | not null, indexed, foreign key | 
| `tag_id`          | integer   | not null, indexed, foreign key | 

+ `question_id` references `questions`
+ `tag_id` references `tags`
+ index on `:question_id, unique: true`
+ index on `:tag_id, unique: true`

  
## `UpVotes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `question_id`     | integer   | not null, indexed, foreign key |
| `answer_id`       | integer   | not null, indexed, foreign key |
| `boolean`         | integer   | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

Questions and answers can have many upvotes
