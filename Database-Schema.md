## Users

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| username       | string        | not null, unique      |
| hashedPassword | string.binary | not null              |
| firstName      | string        | not null              |
| lastName       | string        | not null              |
| bio            | text          | not null              |

## Cats

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| name        | string    | not null              |
| breed       | string    | not null              |
| size        | string    | not null              |
| friendly    | boolean   | not null              |
| coat        | string    | not null              |
| userId      | int       | not null, foreign key |
| imgUrl      | text      |                       |

* `userId` references `users` table

## CatLists

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| name        | string    | not null              |
| userId      | int       | not null, foreign key |

* `userId` references `users` table

## CatsInLists

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| catId       | int       | not null, foreign key |
| catListId   | int       | not null, foreign key |

* `catId` references `cats` table
* `catListId` references `catList` table

## Reviews 

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| userId      | int       | not null, foreign key |
| catId       | int       | not null, foreign key |
| rating      | int       | not null              |
| content     | text      | not null              |

* `userId` references `users` table
* `catId` references `cats` table