# Database Schema
## users
| column name     | data type | details                 |
|-----------------|-----------|-------------------------|
| id              | integer   | not null ,primary key   |
| username        | string    | not null ,indexed,unique|
| email           | string    | not null ,indexed,unique|
| password_digest | string    | not null                |
| session_token   | string    | not null ,indexed,unique|
| created_at      | datetime  | not null                |
| updated_at      | datetime  | not null                |
* index on username, unique: true
* index on email, unique :true
* index on session_token, unique: true

## reviews
| column name | data type | details                      |
|-------------|-----------|------------------------------|
| id          | integer   | not null, primary key        |
| business_id | integer   | not null, indexed,foreign key|
| author_id   | integer   | not null, indexed,foreign key|
| review      | string    | not null                     |
| rating      | integer   | not null                     |
| created_at  | datetime  | not null                     |
| updated_at  | datetime  | not null                     |
* author_id references users
* business_id references businesses 
* index on [:business_id, :author_id], unique: true

## businesses
| column name  | data type | details                      |
|--------------|-----------|------------------------------|
| id           | integer   | not null,primary key         |
| name         | string    | not null                     |
| categories   | string    | not null                     |
| zip_code     | integer   | not null                     |
| state        | string    | not null                     |
| city         | string    | not_null                     |
| review_count | integer   | not null, indexed,foreign key|
| created_at   | datetime  | not null                     |
| updated_at   | datetime  | not null                     |
* review_count references users
* index on review_count