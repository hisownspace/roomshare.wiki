## Users

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| username       | string        | not null, unique      |
| email          | string        | not null, unique      |
| hashedPassword | string.binary | not null              |
| firstName      | string        | not null              |
| lastName       | string        | not null              |
| owner          | boolean       | not null              |

## Rooms

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| ownerId     | int       | not null, foreign key |
| imgUrl      | string    | not null              |
| amenities   | string    | not null              |
| city        | string    | not null              |
| state       | string    | not null              |
| zip         | string    | not null              |
| country     | string    | not null              |
| address     | string    | not null              |

* `ownerId` references `users` table

## Rentals

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| ownerId     | int       | not null, foreign key |
| renterId    | int       | not null, foreign key |
| roomId      | int       | not null, foreign key |
| guests      | int       | not null              |
| checkIn     | date      | not null              |
| checkOut    | date      | not null              |

* `renterId` references `users` table
* `ownerId` references `users` table
* `roomId` references `users` table

## Reviews 

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| userId      | int       | not null, foreign key |
| roomId      | int       | not null, foreign key |
| rating      | int       | not null              |
| content     | text      | not null              |

* `userId` references `users` table
* `roomId` references `rooms` table