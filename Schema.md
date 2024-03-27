## Users

| Column name     | Data Type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| email           | string    | not null, indexed, unique |
| passwordDigest | string    | not null, indexed, unique |
| sessionToken   | string    | not null, indexed, unique |
| heading         | string    | not null                  |
| openToWork      | boolean   | not null                  |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

* index on email, unique: true
* index on session_token, unique: true
* has_many: connections
* has_many: postings

## Connections

| Column name   | Data Type | details               |
|---------------|-----------|-----------------------|
| id            | bigint    | not null, primary key |
| userId       | bigint    | not null, foreign key |
| connectionId | bigint    | not null, foreign key |
| createdAt    | datetime  | not null              |
| updatedAt    | datetime  | not null              |

* user_id references users
* connection_id references users
* index on [user_id, connection_id], unique: true
* belongs_to: user
* belongs_to: connector

## Postings

| Column name | Data Type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| authorId    | bigint    | not null, indexed, foreign key |
| body       | string    | not null                       |
| jobPosting | boolean   | not null                       |
| createdAt  | datetime  | not null                       |
| updatedAt  | datetime  | not null                       |

* author_id references users
* index on author_id
* belongs_to :author
* job_posting indicate if the posting a job posting or not

## Education

## Professional Experience
