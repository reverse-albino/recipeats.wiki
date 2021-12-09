## users
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique      |
| hashed_password | string    | not null              |
| email           | string    | not null, unique      |
| first_name      | string    | not null              |
| last_name       | string    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |