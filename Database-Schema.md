This page will display all my tables
![](https://user-images.githubusercontent.com/91238232/152630211-19a7553d-fc47-488c-aaf0-a2cefedfad6f.png)

## Users
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| username | string | unique, not null, maxLength:20 |
| email | string | unique, not null |
| hashedPassword | string | not null |

- Index on `email, unique:true`
- Index on email, unique:true

## Questions
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| title | string | not null |
| content | string | not null |
| userId | int | ref: > users.id |

- userId references Users Table