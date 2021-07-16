![Database Schema](https://i.ibb.co/VJGXkFz/Screen-Shot-2021-07-16-at-11-01-29-AM.png)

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
| date_location_id | int | not null, foreign key |
| date_location_date | date | not null |
| date_location_time | date time | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `userId` references `Users` table
* `date_location_id` references `Date_locations` table

## Reviews

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| date_location_id | int | not null, foreign key |
| user_id | int | not null, foreign key |
| title | string | not null |
| body | string | not null |
| rating | int | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `userId` references `Users` table
* `date_location_id` references `Date_locations` table

## Date_locations

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| date_type | integer | not null, foreign key |
| price | integer | not null |
| bio | text | not null |
| image | string | not null |
| phone_number | integer | not null |
| address | string | not null |
| city | string | not null |
| state | string | not null |
| zip | string | not null |
| time | string | not null |

* `date_type` references `Date_types` table

## Favorites

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| user_id | int | not null, foreign key |
| date_location_id | int | not null, foreign key |

* `userId` references `Users` table
* `date_location_id` references `Date_locations` table

## Date_types

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| name | string | not null |
| type | string | not null |
| img | string | not null |
