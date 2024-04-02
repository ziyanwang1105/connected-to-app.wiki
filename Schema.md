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
* has_many: postings
* has_many: educations
* has_many: professional_experiences
* has_many: comments
* has_many: likes
* has_one: profile

## Profile

| Column name  | Data Type | details                        |
|--------------|-----------|--------------------------------|
| id           | bigint    | not null, primary key          |
| user_id      | bigint    | not null, indexed, foreign key |
| last_name    | string    | not null                       |
| first_name   | string    | not null                       |
| heading      | text      | not null                       |
| open_to_work | boolean   | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* user_id references users
* belongs_to: user


## Connections

| Column name   | Data Type | details               |
|---------------|-----------|-----------------------|
| id            | bigint    | not null, primary key |
| user_id       | bigint    | not null, foreign key |
| connection_id | bigint    | not null, foreign key |
| status        | string    | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* user_id references users
* connection_id references users
* index on [user_id, connection_id], unique: true
* status indicates the status of the connection, it can be [pending, rejected, connected]
  * user create a connection with other user will create a connection data with pending status
  * when other user accepts the connection the status will change it to connected
  * when other user rejects the connection the status will change it to rejected
* belongs_to: user
* belongs_to: connector

## Postings

| Column name | Data Type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| author_id    | bigint    | not null, indexed, foreign key |
| body       | text    | not null                       |
| job_posting | boolean   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* author_id references users
* index on author_id
* belongs_to :author
* job_posting indicate if the posting a job posting or not
* has_many: comments
* has_many: likes

## Education

| Column name | Data Type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| user_id     | bigint    | not null, indexed, foreign key |
| school_name | string    | not null                       |
| degree_name | string    | not null                       |
| desecription| text    | not null                       |
| start_year  | datetime  | not null                       |
| end_year    | datetime  | not null                       |
| graduated   | boolean   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* user_id references users
* index on user_id
* index on [school_name, degree_name], unique: true
* belongs_to :user
* graduated indicate if the user has graduated from current school and degree, if not the end_year can be null
## Professional Experience

| Column name  | Data Type | details                        |
|--------------|-----------|--------------------------------|
| id           | bigint    | not null, primary key          |
| user_id      | bigint    | not null, indexed, foreign key |
| company_name | string    | not null                       |
| job_title    | string    | not null                       |
| desecription | text    | not null                       |
| start_year   | datetime  | not null                       |
| end_year     | datetime  | not null                       |
| is_current   | boolean   | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* user_id references users
* index on user_id
* index on [company_name, job_title], unique: true
* belongs_to :user
* is_current indicate if the user is currently working in the company and job title, if not the end_year can be null

## Comment

| Column name  | Data Type | details                        |
|--------------|-----------|--------------------------------|
| id           | bigint    | not null, primary key          |
| post_id      | bigint    | not null, indexed, foreign key |
| commenter_id | bigint    | not null, indexed, foreign key |
| body         | text    | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* post_id references posts
* commenter_id references users
* index on post_id
* index on commenter_id
* belongs_to post
* belongs_to commenter

## Like

| Column name  | Data Type | details                        |
|--------------|-----------|--------------------------------|
| id           | bigint    | not null, primary key          |
| post_id      | bigint    | not null, indexed, foreign key |
| liker_id     | bigint    | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* post_id references posts
* liker_id references users
* index on post_id
* index on liker_id
* belongs_to post
* belongs_to liker
