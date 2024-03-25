## Users

| Column name     | Data Type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null, indexed, unique |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on email, unique: true
* index on session_token, unique: true
* has_many: connections

## Connection

| Column name   | Data Type | details               |
|---------------|-----------|-----------------------|
| id            | bigint    | not null, primary key |
| user_id       | bigint    | not null, foreign key |
| connection_id | bigint    | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* user_id references users
* connection_id references users
* index on [user_id, connection_id], unique: true
* belongs_to: user
* belongs_to: connector
