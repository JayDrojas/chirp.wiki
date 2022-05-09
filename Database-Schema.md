[DB Schema link](https://dbdiagram.io/d/62799f667f945876b6e6175e)

# **Database Schema**

## `Users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, unique          |
| email           | string    | not null, indexed, unique |
| password        | string    | not null                  |
| profile_picture | text      | not null                  |

## `Tweets`

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| user_id         | integer   | not null, foreign key | 
| content         | decimal   | not null              |
| created_at_date | date      | not null              |

## `Comments/Replies`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| tweet_id       | integer   | not null              |
| content        | text      | not null              |
| user_id        | int       | not null              |

* `tweet_id` references `Tweets` table
* `user_id` references `Users` table


## `Follows`

| column name      | data type | details                                     |
|------------------|-----------|---------------------------------------------|
| is_owned         | boolean   |                                             |
| user_id          | integer   | not null, indexed, primary key, foreign key |
| follower_id      | integer   | not null, indexed, primary key, foreign key |

* `user_id` references `Users` table 
* `follower_id` references `Users` table, follower_id will be the one who makes the follow connection.

## `User Images`

| column name   | data type | details                                     |
|---------------|-----------|---------------------------------------------|
| id            | integer   | not null,  primary key                      |
| image         | string    | not null                                    |
| user_id       | integer   | not null, indexed                           |

* `user_id` references `Users` table

## `Tag Link`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| tag_id        | integer   | not null, indexed, foreign key |
| tweet_id      | integer   | not null, indexed, foreign key |

* `tag_id` references `Tags` table
* `tweet_id` references `Tweets` table


## `Tags`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| title         | string    | not null, indexed, foreign key |