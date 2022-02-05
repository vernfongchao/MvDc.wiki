This page will display all my tables
![](https://user-images.githubusercontent.com/91238232/152630211-19a7553d-fc47-488c-aaf0-a2cefedfad6f.png)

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