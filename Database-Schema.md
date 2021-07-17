![Database Schema](https://i.ibb.co/VJGXkFz/Screen-Shot-2021-07-16-at-11-01-29-AM.png)

## Users

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| first_name | string | not null |
| last_name| string | not null |
| username| string | not null |
| profile_img_url| string | |
| email | string | unique, not null, indexed |
| hashedPassword | string.binary | not null |

* index on `email, unique: true`

## Date_types

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| type | string | not null |

## Venues

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| creator_id | integer | foreign key |
| name | string | not null |
| date_type | integer | not null, foreign key |
| price | integer | not null |
| description | text | not null |
| image_url | string | not null |
| phone_number | integer | not null |
| address | string | not null |
| city | string | not null |
| state | string | not null |
| zipcode | string | not null |
| operation_hours | string | not null |

* `creator_id` references `Users` table
* `date_type` references `Date_types` table

## Reservations

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| user_id | int | not null, foreign key |
| venue_id | int | not null, foreign key |
| reservation_date | date | not null |
| reservation_time | date time | not null |
| party_size | integer | not null |
| duration | integer | not null |

* `userId` references `Users` table
* `venue_id` references `Venues` table

## Reviews

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| user_id | int | not null, foreign key |
| venue_id | int | not null, foreign key |
| title | string | not null |
| body | string | not null |
| rating | int | not null |

* `user_id` references `Users` table
* `venue_id` references `Venues` table

## Favorites

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| user_id | int | not null, foreign key |
| venue_id | int | not null, foreign key |

* `user_id` references `Users` table
* `venue_id` references `Venues` table