
# **Database Schema**

## `users`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | Integer   | Not Null, Primary Key |
| displayName | String    | Not Null              |
| email       | String    | Not Null, unique      |
| hashedPW    | String    | Not Null              |
| created_at  | dateTime  | Not Null              |
| update_at   | dataTime  | Not Null              |

* unique: true`

## `questions`

| Column Name | Data Type   | Details               |
|-------------|-------------|-----------------------|
| id          | Integer     | Not Null, Primary Key |
| title       | String(150) | Not Null              |
| comment     | text        | Not Null              |
| user_id     | Integer     | Not Null, Foreign Key |
| created_at  | dateTime    | Not Null              |
| update_at   | dataTime    | Not Null              |


* `user_id` references `users` table

## `answers`

| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | Integer   | Not Null, Primary Key |
| comment      | text      | Not Null              |
| questions_id | Integer   | Not Null, Foeign Key  |
| created_at   | dateTime  | Not Null              |
| update_at    | dateTime  | Not Null              |


* `questions_id` references `questions` table