# YouToo Database Schema
## **Users**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null, indexed, unique |
| last_name       | string    | not null, index           |
| email           | string    | not null, indexed, unique |
| image_url       | string    | not null, unique          |
| pw_digest       | string    | not null, indexed, unique |
| session_ token  | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | dateime   | not null                  |


## **Videos**

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null, indexed              |
| description | text      |                                |
| creator_id  | integer   | not null, foreign key, indexed |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## **Comments**

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| video_id    | integer   | not null, foreign key, indexed |
| user_id     | integer   | not null, foreign key, indexed |
| body        | text      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## **Likes**

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| video_id    | integer   | not null, foreign key, indexed |
| creator_id  | integer   | not null, foreign key, indexed |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

### Plus Bonuses???
