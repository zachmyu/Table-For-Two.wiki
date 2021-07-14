![Database Schema](https://i.ibb.co/56Bqshf/Screen-Shot-2021-07-14-at-6-49-09-PM.png)

## Users

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| firstName | string | not null |
| lastName | string | not null |
| age | integer | not null|
| userName | string | not null |
| email | string | unique, not null, indexed |
| avatar | string | |
| hashedPassword | string.binary | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* index on `email, unique: true`

## Photos

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| title | string | not null |
| description | text | not null |
| imgUrl | string | not null |
| userId | integer | not null, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `userId` references `Users` table

## Albums

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| title | string | not null |
| description | string | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

## Photo_Albums

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| photoId | integer | not null, foreign key |
| albumId | integer | not null, foreign key |

* `photoId` references `Photos` table
* `albumId` references `Albums` table

## Tags

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| name | string | not null |

## Tag_Photo

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| photoId | integer | not null, foreign key |
| tagId | integer | not null, foreign key |

* `photoId` references `Photos` table
* `tagId` references `Tags` table

## Follows

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| followerId | integer | not null, foreign key |
| followingId | integer | not null, foreign key |

* `followerId` references `Users` table
* `followingId` references `Users` table

## Favorites

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| photoId | integer | not null, foreign key |

* `userId` references `Users` table
* `photoId` references `Photos` table

## Comments

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| body | string | not null |
| userId | integer | not null, foreign key |
| photoId | integer | not null, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |