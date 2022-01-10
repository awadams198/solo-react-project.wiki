# Database Schema

## `Users`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| username       | string    | not null, unique      |
| email          | string    | not null, unique      |
| hashedPassword | string.binary| not null           |
| createdAt      | date      | not null              |
| updatedAt      | date      | not null              |



## `Sodas`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| userId         | integer   | not null, foreign key |            |
| name           | varchar   | not null              |
| description	 | text      | not null              |
| imageUrl	 | varchar   | not null              |
| createdAt	 |datetime   | not null              |
| updatedAt      | date      | not null              |
