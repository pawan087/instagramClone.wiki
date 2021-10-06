## `Users`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   username    | String      | not null, unique  |
|   firstName    | String      | not null  |
| lastName | String      | not null    |
| email | String      | not null, unique    |
| hashedPassword | String      | not null    |
* Email `unique: true`
* hashedPassword `unique: true`

## `Images`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   user_id    | integer      | not null  |
|   title    | String      | not null  |
| caption | String      |   none  |
| email | String      | not null, unique    |
| image_url | String      | not null    |

* `user_id` references `Users` table

## `Likes`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   user_id    | integer      | not null  |
|   image_id    | integer     | not null  |
* `user_id` references `Users` table
* `image_id` references `Images` table

## `Comments`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   user_id    | integer      | not null  |
|   image_id    | integer      | not null  |
| body | String      |   not null  |
* `user_id` references `Users` table
* `image_id` references `Images` table


## `Following`

| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   user_id    | integer      | not null  |
|   user_follows_id   | integer      | not null  |
* `user_id` references `Users` table
* `user_follows_id` references `Users` table