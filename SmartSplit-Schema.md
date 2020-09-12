### users_table

| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not_null, primary_key     |
| name            | string    | not_null                  |
| email           | string    | not_null, unique, indexed |
| password_digest | string    | not_null                  |
| session_token   | string    | not_null, indexed, unique |
| created_at      | datetime  | not_null                  |
| updated_at      | datetime  | not_null                  |

### user_finance_table

| column_name       | data_type | details               |
|-------------------|-----------|-----------------------|
| id                | integer   | not_null, primary_key |
| profile_id        | integer   | not_null, foreign_key |
| amount_payable    | float     |                       |
| amount_receivable | float     |                       |
| created_at        | datetime  | not_null              |
| updated_at        | datetime  | not_null              |

### friends_table

| column_name | data_type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not_null, primary_key          |
| profile_id  | integer   | not_null, foreign_key          |
| friend_id   | integer   | not_null, foreign_key, indexed |
| created_at  | datetime  | not_null                       |
| updated_at  | datetime  | not_null                       |

### expense_table

| column_name           | data_type | details                        |
|-----------------------|-----------|--------------------------------|
| id                    | integer   | not_null, primary_key          |
| profile_id            | integer   | not_null, foreign_key, indexed |
| amount                | float     | not_null                       |
| description           | string    | not_null                       |
| paid_by               | integer   | not_null, foreign_key, indexed |
| category_id           | integer   | not_null, foreign_key, indexed |
| sub_category_id       | integer   | foreign_key, indexed           |
| additional_details_id | integer   | foreign_key, indexed           |
| date                  | date      | not_null                       |
| split_type            | string    | not_null                       |
| created_at            | datetime  | not_null                       |
| updated_at            | datetime  | not_null                       |

### expense_details_table

| column_name | data_type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not_null, primary_key          |
| expense_id  | integer   | not_null, foreign_key, indexed |
| friend_id   | integer   | not_null, foreign_key, indexed |
| paid_by     | integer   | not_null, foreign_key, indexed |
| amount_paid | float     |                                |
| created_at  | datetime  | not_null                       |
| updated_at  | datetime  | not_null                       |

* total amount_paid for an expense id should always match up to the amount from expense table (as multiple people can pay share of total expense)

### category_table

| column_name       | data_type | details               |
|-------------------|-----------|-----------------------|
| id                | integer   | not_null, primary_key |
| name              | string    | not_null              |
| logo              | string    |                       |
| sub_category_id   | integer   | foreign_key, indexed  |
| sub_category_name | string    |                       |
| sub_category_logo | string    | not_null              |
| created_at        | datetime  | not_null              |
| updated_at        | datetime  | not_null              |

### additional_details_table

| column_name | data_type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not_null, primary_key |
| notes       | text      |                       |
| asset       | string    |                       |
| created_at  | datetime  | not_null              |
| updated_at  | datetime  | not_null              |

* asset is an image or pdf