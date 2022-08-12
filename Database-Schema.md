# Database Schema

## `users`
| **Column Name** | **Type**  | **Details**               |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary_key     |
| `email`           | string    | not null, indexed, unique |
| `session_token`   | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `created_at`      | datettime | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `email`, unique constraint
- index on `session_token`, unique constraint
- `has_many :profiles`

## `profiles`
| **Column Name** | **Type**  | **Details**                    |
|-----------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary_key          |
| `name`            | string    | not null, indexed              |
| `user_id`         | integer   | not null, indexed, foreign key |
| `avatar`          | text      | not null                       |
| `created_at`      | datettime | not null                       |
| `updated_at`      | datetime  | not null                       |

- index on `name`
- index on `user_id`
- index on `[name, user_id]`, unique constraint
- `belongs_to :user`
- `has_many lists`

## `videos`
| **Column Name** | **Type** | **Details**           |
|-----------------|----------|-----------------------|
| `id`              | integer  | not null, primary_key |
| `title`           | string   | not null, indexed     |
| `description`     | text     | not null              |
| `rating`          | string   | not null              |
| `year`            | integer  | not null              |
| `runtime`         | string  | not null              |
| `video_type`      | string   | not null              |
| `created_at`      | datetime | not null              |
| `updated_at`      | datetime | not null              |

- index on `title`
- `has_many video_genres`
- `has_many genres through video_genres`
- `has_many lists`

## `genre`
| **Column Name** | **Type** | **Details**               |
|-----------------|----------|---------------------------|
| `id`              | integer  | not null, primary_key     |
| `name`            | string   | not null, indexed, unique |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |

- index on `name`, unique constraint
- `has_many video_genres`
- `has_many videos through video_genres`

## `video_genres`
| **Column Name** | **Type** | **Details**                    |
|-----------------|----------|--------------------------------|
| `id`              | integer  | not null, primary_key          |
| `video_id`        | integer  | not null, indexed, foreign_key |
| `genre_id`        | integer  | not null, indexed, foreign_key |
| `created_at`      | datetime | not null                       |
| `updated_at`      | datetime | not null                       |

- index on `video_id`
- index on `genre_id`
- `belongs_to video`
- `belongs_to genre`

## `lists`
| **Column Name** | **Type** | **Details**                    |
|-----------------|----------|--------------------------------|
| `id`             | integer  | not null, primary_key          |
| `video_id`        | integer  | not null, indexed, foreign_key |
| `profile_id`         | integer  | not null, indexed, foreign_key |
| `created_at`      | datetime | not null                       |
| `updated_at`      | datetime | not null                       |

- index on `video_id`
- index on `profile_id`
- `belongs_to profile`
- `belongs_to video`