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
| created_at  | timestamp   |        not null       |
| updated_at  | timestamp   |        not null       |

* userId references Users.id
* questionId references Questions.id

***
## Comments

| Column Name | Data Type   |        details        |   
| ----------- | ----------- |-----------------------|
| id          | integer     |not null, primary key  |
| userId        | integer        |  not null      |
| answerId       | integer        |     not null          |
| commentText       | text        |     not null          |
| created_at  | timestamp   |        not null       |
| updated_at  | timestamp   |        not null       |

* userId references Users.id
* answerId references Answer.id

***
## Votes

| Column Name | Data Type   |        details        |   
| ----------- | ----------- |-----------------------|
| id          | integer     |not null, primary key  |
| userId        | integer        |  not null      |
| questionId       | integer        |    allow null         |
| answerId       | integer        |    allow null          |
| voteStatus       | boolean        |     not null          |
| created_at  | timestamp   |        not null       |
| updated_at  | timestamp   |        not null       |

* userId references Users.id
* questionId references Question.id
* answerId references Answer.id




