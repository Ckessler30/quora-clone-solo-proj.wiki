# Database Schema

## Users

| Column Name | Data Type   |        details        |   
| ----------- | ----------- |-----------------------|
| id          | integer     |not null, primary key  |
| name        | string        |     not null          |
| email       | string        |   unique, not null    |
| hashedpassword | string|        not null    |
| created_at  | timestamp   |        not null       |
| updated_at  | timestamp   |        not null       |




***
## Questions

| Column Name | Data Type   |        details        |   
| ----------- | ----------- |-----------------------|
| id          | integer     |not null, primary key  |
| userId        | integer        |  not null      |
| title       | text        |     not null          |
| questionText       | text        |     not null          |
| questionImg       | text        |     allow null          |
| votes       | integer        |     not null          |
| created_at  | timestamp   |        not null       |
| updated_at  | timestamp   |        not null       |

* userId references Users.id


***
## Answers

| Column Name | Data Type   |        details        |   
| ----------- | ----------- |-----------------------|
| id          | integer     |not null, primary key  |
| userId        | integer        |  not null      |
| questionId       | integer        |     not null          |
| answerText       | text        |     not null          |
| votes       | integer        |     not null          |
| created_at  | timestamp   |        not null       |
| updated_at  | timestamp   |        not null       |

* userId references Users.id
* questionId references Questions.id