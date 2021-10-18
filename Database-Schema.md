# Changes
* change hashedPassword string to string.binary
* change users table username to unique
* change string to string(50) or string(255) for stuff 
* change content type from string to text
* change answersId to answerId
* change category to unique
----------------------------------------------------------

## Users Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| username | string | not null, unique |
| email | string | not null, unique |
| hashedPassword | string | not null|
hashedPassword string.binary

## Questions Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| title | string | not null |
| content | text| |
| userId | integer | not null, foreign key |
| categoryId | integer | not null, foreign key |

`userId` references the `Users` table,
`categoryId` references the `Categories` table

## Answers Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| content | text| not null |
|questionId | integer | not null, foreign key|
| userId | integer | not null, foreign key|

`questionId` references the `Questions` Table,
`userId` references the `Users` table

## Comments Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| content | text| not null |
| answerId | integer | not null, foreign key |
| userId | integer | not null, foreign key |

`answerId` references the `Answers` table,
`userId` references the `Users` table

## Categories Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| category | string | not null |



