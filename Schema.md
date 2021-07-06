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

* indexed on `email, unique: true`
* indexed on `session_token, unique: true`

## `Locations`
| Column Name |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| title |    string   |   not null|
| description |    text   |   not null |
| price |  integer |   not null |
| longitude |    string   |   not null |
| latitude | string | not null |
| host_id |    integer   |   not null, foreign key |
| created_at |   datetime  |  not null |
| updated_at |   datetime  |  not null |

* indexed on `host_id`
* `host_id` references `users`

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

* indexed on `start_date`
* indexed on `end_date `
* indexed on `user_id`
* indexed on `location_id `
* `user_id` references `users`
* `location_id ` references `locations`

## `Reviews`
| Column Name |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| title |    string   |   not null|
| body |   text |   not null|
| author_id|    integer   |   not null, foreign key |
| location_id |    integer   |   not null, foreign key |
| created_at |   datetime  |  not null |
| updated_at |   datetime  |  not null |

* indexed on `author_id`
* indexed on `location_id `
* `author_id` references `users`
* `location_id ` references `locations`
