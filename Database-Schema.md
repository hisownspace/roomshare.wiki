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
| imageUrl    | string    | not null              |
| amenities   | string    |                       |
| city        | string    | not null              |
| state       | string    |                       |
| zip         | string    |                       |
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
* `roomId` references `rooms` table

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