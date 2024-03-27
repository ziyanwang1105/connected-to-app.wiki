## Users

| Column name     | Data Type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null, indexed, unique |
| session_token   | string    | not null, indexed, unique |
| heading         | string    | not null                  |
| open_to_work      | boolean   | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on email, unique: true
* index on session_token, unique: true
* has_many: connections
* has_many: postings

## Connections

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

## Postings

| Column name | Data Type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| author_id    | bigint    | not null, indexed, foreign key |
| body       | string    | not null                       |
| job_posting | boolean   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* author_id references users
* index on author_id
* belongs_to :author
* job_posting indicate if the posting a job posting or not

## Education

## Professional Experience
