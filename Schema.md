# Database Schema

| column name  | data type | details                      |
|--------------|-----------|------------------------------|
| id           | integer   | not null,primary key         |
| name         | string    | not null                     |
| categories   | string    | not null                     |
| zip_code     | integer   | not null                     |
| state        | string    | not null                     |
| city         | string    | not_null                     |
| review_count | integer   | not null,indexed,foreign key |
| created_at   | datetime  | not null                     |
| updated_at   | datetime  | not null                     |