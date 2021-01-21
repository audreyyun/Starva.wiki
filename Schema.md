# Postgres Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `created_at`      | string    | not null                  |

* a user `has_many` comments
* a user `has_many` workouts 

## `routes`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| route_name  | string    | not null              |
| distance    | integer   | not null              |
| activity    | string    | not null              |
| start_lat   | float     | not null              |
| start_long  | float     | not null              |
| end_lat     | float     | not null              |
| end_long    | float     | not null              |
| description | text      |                       |
| created_at  | string    | not null              |
| updated_at  | string    | not null              |
* a route `belongs_to` a user

## `workouts`

| column name     | data type | details                                |
|-----------------|-----------|----------------------------------------|
| `id`            | integer   | not null, primary key                  |
| `athlete_id`    | string    | not null, indexed, unique, foreign key |
| `route_id`      | string    | indexed, unique, foreign key           |
| `workout_title` | integer   | not null                               |
| `Date`          | integer   | not null                               |
| `Time`          | integer   | not null                               |
| `distance`      | integer   |                                        |
| `elevation`     | integer   |                                        |
| `duration`      | string    | not null                               |
| `description`   | text      |                                        |
| `sport`         | string    | not null                               |
| `created_at`    | string    | not null                               |
| `updated_at`    | string    | not null                               |

* a workout `belongs_to` a user 
* a workout `has_one` route
* a workout `has_many` kudos
* a workout `has_many` comments

## Tables for Bonus Features
## `comments`

| column name  | data type | details                                |
|--------------|-----------|----------------------------------------|
| `id`         | integer   | not null, primary key                  |
| `author_id`  | integer   | not null, indexed, unique, foreign key |
| `workout_id` | integer   | not null, indexed, unique, foreign key |
| `body`       | text      | not null                               |
| `created_at` | string    | not null                               |
| `updated_at` | string    | not null                               |

* a `comment` belongs to a user through the `author_id`
* a `comment` belongs to an activity/workout through the `workout_id`


## `kudos`

| column name   | data type | details                                |
|---------------|-----------|----------------------------------------|
| `id`          | integer   | not null, primary key                  |
| `user_id`     | integer   | not null, indexed, unique, foreign key |
| `activity_id` | text      | not null, indexed, unique, foreign key |
| `created_at`  | string    | not null                               |
| `updated_at`  | string    | not null                               |

* a `kudos` belongs to a user through `user_id`
* a `kudos` belongs to an exercise activity/ workout through `activity_id`


## `friendships` (Joins Table)

| column name  | data type | details                                |
|--------------|-----------|----------------------------------------|
| `id`         | integer   | not null, primary key                  |
| `user_id`    | integer   | not null, foreign key                  |
| `friend_id`  | integer   | not null, foreign key                  |
| `created_at` | string    | not null                               |
| `updated_at` | string    | not null                               |

* will `belong_to` currentUser by `user_id`
* will `belong_to` another user by `friend_id`