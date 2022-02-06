# Schema

![](https://user-images.githubusercontent.com/91238232/152706079-1a78ddf0-0c7e-42b2-b0a6-4a73823f504c.png)

# Tables

## Users
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key |
| email | string | not null, minLength: 3, maxLength: 256, indexed, unique |
| username | string | not null, minLength: 3, maxLength: 30, indexed, unique |
| hashedPassword | string | not null, minLength && maxLength: 60 |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- Index on `email, unique: true`
- Index on `username, unique: true`

## Questions
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| title | string | not null |
| content | string | not null |
| userId | int | not null, foreign key|
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `userId` references `Users` Table

## Answers
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| content | string | not null |
| userId | int | not null, foreign key |
| questionId | int | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `userId` references `Users` Table
- `questionId` references `Questions` Table

## Comments 
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| content | string | not null |
| userId | int | not null, foreign key  |
| answerId | int | not null, foreign key  |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `userId` references `Users` Table
- `answerId` references `Answers` Table

## Topics
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| title | string | not null, indexed, unique |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- Index on `title, unique: true`

## Question_Topics
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null primary key  |
| questionId | int | not null foreign key |
| topicId | int | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `questionId` references `Questions` Table
- `answerId` references `Answers` Table

## Question_Upvotes
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key |
| userId | int | not null, foreign key |
| questionId | int | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `userId` references `Users` Table
- `questionId` references `Questions` Table

## Question_Downvotes 
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| userId | int | not null, foreign key |
| questionId | int | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `userId` references `Users` Table
- `questionId` references `Questions` Table

## Answer_Upvotes
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| userId | int | not null, foreign key  |
| answerId | int | not null, foreign key  |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `userId` references `Users` Table
- `answerId` references `Answers` Table

## Answer_Downvotes 
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| userId | int | not null, foreign key  |
| answerId | int | not null, foreign key  |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `userId` references `Users` Table
- `answerId` references `Answers` Table

## Comment_Upvotes
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| userId | int | not null, foreign key  |
| commentId | int | not null, foreign key  |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `userId` references `Users` Table
- `commentId` references `Comments` Table

## Comment_Downvotes 
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| userId | int | not null, foreign key  |
| commentId | int | not null, foreign key  |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `userId` references `Users` Table
- `commentId` references `Comments` Table

## Replies
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| content | string | not null |
| userId | int | not null, foreign key  |
| commentId | int | not null, foreign key  |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `userId` references `Users` Table
- `commentId` references `Comments` Table

## Reply_Upvotes
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| userId | int | not null, foreign key  |
| replyId | int | not null, foreign key  |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `userId` references `Users` Table
- `replyId` references `Replies` Table

## Reply_Downvotes 
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| userId | int | not null, foreign key  |
| replyId | int | not null, foreign key  |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `userId` references `Users` Table
- `replyId` references `Replies` Table