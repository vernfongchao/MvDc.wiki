This page will display all my tables
![](https://user-images.githubusercontent.com/91238232/152630977-513ef9a4-742a-4710-89cf-cf6c72208c10.png)

## Users
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, pk |
| username | string | not null, minLength: 3, maxLength: 30, indexed, unique |
| email | string | not null, minLength: 3, maxLength: 256, indexed, unique |
| hashedPassword | string | not null, minLength && maxLength: 60 |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- Index on `email, unique:true`
- Index on `email, unique:true`

## Questions
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, pk  |
| content | string | not null |
| userId | int | not null, foreign key|
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `userId` references `Users` Table

## Answers
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, pk |
| content | string | not null |
| userId | int | not null, foreign key |
| questionId | int | not null, foreign key |

- `userId` references `Users` Table
- `questionId` references `Questions` Table

## Comments 
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, pk |
| content | string | not null |
| userId | int | not null, foreign key  |
| answerId | int | not null, foreign key  |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `userId` references `Users` Table
- `answerId` references `Answers` Table