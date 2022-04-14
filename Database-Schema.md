`users`
| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| display_name    | string    | not null, indexed         |
| title           | string    |                           |
| status          | string    |                           |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
#### Details
* `display_name` is indexed to allow for quick search of users
* `email` and `session_token` must be unique
#### Associations
* A user `has_many` subscribed channels
* A user `has_many` created channels
* A user `has_many` authored messages
* A user `has_many` created message groups

`messages`

`channels`

`message_groups`


