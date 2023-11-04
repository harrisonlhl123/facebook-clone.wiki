Users:

| name            | type     | validations               |
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |
| email           | string   | not null, indexed, unique |
| first_name      | string   | not null                  |
| last_name       | string   | not null                  |
| email           | string   | not null, indexed, unique |
| password_digest | string   | not null                  |
| session_token   | string   | not null, indexed, unique |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |

+ username and session_token will be indexed for searching. They will also be unique.
+ users has_many posts and comments. Extras: has_many likes.

Posts:

| name       | type     | validations                    |
|------------|----------|--------------------------------|
| id         | integer  | not null, primary key          |
| body       | text     | not null                       |
| author_id  | integer  | not null, indexed, foreign key |
| created_at | datetime | not null                       |
| updated_at | datetime | not null                       |

+ author_id is used to reference a user.
+ belongs_to a user.

Comments:

| name       | type     | validations                    |
|------------|----------|--------------------------------|
| id         | integer  | not null, primary key          |
| user_id    | integer  | not null, indexed, foreign key |
| post_id    | integer  | not null, indexed, foreign key |
| body       | string   | not null                       |
| created_at | datetime | not null                       |
| updated_at | datetime | not null                       |

+ user_id is used to reference a user.
+ post_id is used to reference a post.
+ belongs_to a user and a post
