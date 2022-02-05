This page will display all my tables
![](https://user-images.githubusercontent.com/91238232/152630211-19a7553d-fc47-488c-aaf0-a2cefedfad6f.png)

## Users
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| username | string | unique, not null, maxLength:20 |
| email | string | unique, not null |
| hashedPassword | string | not null |

- index on email, unique:true
- index on email, unique:true