# Database Schema (Postgres)
## `Users`
| Column Name |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| email |    string   |   not null, unique, indexed |
| f_name |    string   |   not null |
| l_name |    string   |   not null |
| password_digest |    string   |   not null|
| session_token |    string   |   not null, unique, indexed |
| created_at |   datetime  |  not null |
| updated_at |   datetime  |  not null |

## `Locations`
| Column Name |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| title |    string   |   not null, indexed |
| description |    text   |   not null |
| images |  array  |   not null |
| longitude |    string   |   not null |
| latitude | string | not null |
| host_id |    integer   |   not null, foreign key |
| created_at |   datetime  |  not null |
| updated_at |   datetime  |  not null |

## `Reservations`
| Column Name |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| start_date |   date   |   not null, indexed |
| end_date |   date   |   not null, indexed |
| user_id |    integer   |   not null, foreign key |
| location_id |    integer   |   not null, foreign key |
| created_at |   datetime  |  not null |
| updated_at |   datetime  |  not null |

## `Reviews`
| Column Name |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| title |    string   |   not null, indexed |
| body |   text |   not null, foreign key |
| author_id|    integer   |   not null, foreign key |
| location_id |    integer   |   not null, foreign key |
| created_at |   datetime  |  not null |
| updated_at |   datetime  |  not null |
