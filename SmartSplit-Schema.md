users_table

| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not_null, primary_key     |
| name            | string    | not_null                  |
| email           | string    | not_null, unique, indexed |
| password_digest | string    | not_null                  |
| session_token   | string    | not_null, indexed, unique |
| created_at      | datetime  | not_null                  |
| updated_at      | datetime  | not_null                  |