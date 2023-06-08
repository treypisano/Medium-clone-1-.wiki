## Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## `articles`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| title       | string    | not null, unique               |
| body        | string    | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| tag_id      | bigint    | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## `tags`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | bigint    | not null, primary key |
| article_id  | bigint    | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `claps`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| article_id  | bigint    | not null, indexed, foreign key |
| user_id     | bigint    | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |