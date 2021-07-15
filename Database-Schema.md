![Database Schema](https://i.ibb.co/56Bqshf/Screen-Shot-2021-07-14-at-6-49-09-PM.png)

## Users

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| firstName | string | not null |
| lastName | string | not null |
| userName | string | not null |
| email | string | unique, not null, indexed |
| profileImg | string | |
| hashedPassword | string.binary | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* index on `email, unique: true`

## Reservations

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| user_id | int | not null, foreign key |
| restaurant_id | int | not null, foreign key |
| reservation_date | date | not null |
| reservation_time | date time | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `userId` references `Users` table
* `restaurant_id` references `Restaurants` table

## Reviews

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| restaurant_id | int | not null, foreign key |
| user_id | int | not null, foreign key |
| title | string | not null |
| body | string | not null |
| body | int | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `userId` references `Users` table
* `restaurant_id` references `Restaurants` table

## Restaurants

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| food_type | integer | not null, foreign key |
| price | integer | not null |
| bio | text | not null |
| image | string | not null |
| phone_number | integer | not null |
| address | string | not null |
| city | string | not null |
| state | string | not null |
| zip | string | not null |
| time | string | not null |

* `food_type` references `FoodTypes` table

## Favorites

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| user_id | int | not null, foreign key |
| restaurant_id | int | not null, foreign key |

* `userId` references `Users` table
* `restaurant_id` references `Restaurants` table

## FoodTypes

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| name | string | not null |
| type | string | not null |
| img | string | not null |
