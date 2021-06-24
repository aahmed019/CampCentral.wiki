# Database Schema (Postgres)
### Users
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
