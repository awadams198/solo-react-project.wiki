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