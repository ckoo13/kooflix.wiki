# Database Schema

## Users
| **Column Name** | **Type**  | **Details**               |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary_key     |
| email           | string    | not null, indexed, unique |
| session_token   | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| created_at      | datettime | not null                  |
| updated_at      | datetime  | not null                  |

- index on `email`, unique constraint
- index on `session_token`, unique constraint

## Profiles
| **Column Name** | **Type**  | **Details**                    |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary_key          |
| name            | string    | not null, indexed              |
| user_id         | integer   | not null, indexed, foreign key |
| avatar          | text      | not null                       |
| created_at      | datettime | not null                       |
| updated_at      | datetime  | not null                       |

- index on `name`
- index on `user_id`
- index on `[name, user_id]`, unique constraint

## Videos
| **Column Name** | **Type** | **Details**           |
|-----------------|----------|-----------------------|
| id              | integer  | not null, primary_key |
| title           | string   | not null, indexed     |
| description     | text     | not null              |
| rating          | string   | not null              |
| year            | integer  | not null              |
| runtime         | integer  | not null              |
| video_type      | string   | not null              |
| created_at      | datetime | not null              |
| updated_at      | datetime | not null              |

- index on `title`

## Genre
| **Column Name** | **Type** | **Details**               |
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary_key     |
| name            | string   | not null, indexed, unique |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |

- index on `name`, unique constraint

## Video Genres
| **Column Name** | **Type** | **Details**                    |
|-----------------|----------|--------------------------------|
| id              | integer  | not null, primary_key          |
| video_id        | integer  | not null, indexed, foreign_key |
| genre_id        | integer  | not null, indexed, foreign_key |
| created_at      | datetime | not null                       |
| updated_at      | datetime | not null                       |

- index on `video_id`
- index on `genre_id`

## Lists
| **Column Name** | **Type** | **Details**                    |
|-----------------|----------|--------------------------------|
| id              | integer  | not null, primary_key          |
| video_id        | integer  | not null, indexed, foreign_key |
| user_id         | integer  | not null, indexed, foreign_key |
| created_at      | datetime | not null                       |
| updated_at      | datetime | not null                       |

- index on `video_id`
- index on `user_id`