# Database Schema
## `users`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   username    | String      | not null, unique  |
|   firstName    | String      | not null  |
| lastName | String      | not null    |
| email | String      | not null, unique    |
| hashedPassword | String      | not null    |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* Email `unique: true`
* hashedPassword `unique: true`