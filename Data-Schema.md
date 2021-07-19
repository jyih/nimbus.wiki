![data-schema](https://github.com/jyih/nimbus/references/data-schema.png)

## Users
| column name | data type | constraints |
| ------ | ------ | ------ |
| id | serial | primary key
| userName | string | not nullable, unique
| email | string | not nullable, unique
| hashedPassword | string | not nullable

## Albums
| column name | data type | constraints |
| ------ | ------ | ------ |
| id | serial | primary key
| userId | integer | not nullable
| title | string | not nullable
| imageUrl | string | 

## Songs
| column name | data type | constraints |
| ------ | ------ | ------ |
| id | serial | primary key
| userId | string | not nullable, FK 
| albumId | integer | FK
| url | integer | not nullable
| title | string | not nullable

## Comments
| column name | data type | constraints |
| ------ | ------ | ------ |
| id | serial | primary key
| userId | integer | not nullable, FK 
| songId | integer | not nullable, FK 
| body | string | not nullable
