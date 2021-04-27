## users

|   column name   | data type |        details       |
| --------------- | --------- | -------------------- |
| id              | integer   | not null, serial, pk |
| username        | string    | not null, unique     |
| email           | string    | not null, unique     |
| hashedPassword  | string    | not null, unique     |
| createdAt       | datetime  | not null             |
| updatedAt       | datetime  | not null             |

## products

| column name | data type |        details       |
| ----------- | --------- | -------------------- |
| id          | integer   | not null, serial, pk |
| name        | string    | not null             |
| imageUrl    | string    | not null             |
| description | string    | not null             |
| price       | decimal   | not null             |
| createdAt   | datetime  | not null             |
| updatedAt   | datetime  | not null             |


## reviews

| column name | data type |        details       |
| ----------- | --------- | -------------------- |
| id          | integer   | not null, serial, pk |
| content     | string    | not null             |
| rating      | integer   | not null, 0-5        |
| userId      | integer   | not null, fk         |
| productId   | integer   | not null, fk         |
| createdAt   | datetime  | not null             |
| updatedAt   | datetime  | not null             |
* userId references users table
* productId references products table

## orders

| column name | data type |        details       |
| ----------- | --------- | -------------------- |
| id          | integer   | not null, serial, pk |
| userId      | integer   | not null, fk         |
| productId   | integer   | not null, fk         |
* userId references users table
* productId references products table
