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
| userId         | integer   | not null, foreign key |            
| name           | varchar   | not null              |
| description	 | text      | not null              |
| imageUrl	 | varchar   | not null              |
| createdAt	 | datetime  | not null              |
| updatedAt      | date      | not null              |
* `userId` references `Users` table

## `Checkins`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id	         | integer   | not null, primary key |
| userId         | integer   | not null, foreign key |
| drinkId	 | integer   | not null, foreign key |
| location	 | varchar   | not null              |
| createdAt	 | datetime  | not null              |     
| updatedAt	 | datetime  | not null              |
* `userId` references `Users` table
* `drinkId` references `Sodas` table