# Database Schema (Postgres)
## `Users`
| Column Name |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| email |    string   |   not null, unique, indexed |
| username |    string   |   not null, unique, indexed |
| name |    string   |   not null|
| password_digest |    string   |   not null|
| session_token |    string   |   not null, unique, indexed |
| created_at |   datetime  |  not null |
| updated_at |   datetime  |  not null |

## `Boards`
| Column Name |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| title |    string   |   not null, indexed |
| user_id |    string   |   not null, foreign key |
| created_at |   datetime  |  not null |
| updated_at |   datetime  |  not null |

## `Pins`
| Column Name |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| title |    string   |   not null, indexed |
| img_url |    string   |   not null |
| user_id |    integer   |   not null, foreign key |
| board_id|    integer   |   not null, foreign key |
| created_at |   datetime  |  not null |
| updated_at |   datetime  |  not null |