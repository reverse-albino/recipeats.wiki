## Users
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique      |
| hashed_password | string    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## Recipes
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| title           | string    | not null, unique      |
| ingredients     | string    | not null              |
| instructions    | string    | not null, unique      |
| image           | img    | not null              |
| author          | string    | not null              |
| ratingId        | int    | not null              |
| reviewId       | int    | not null              |
| categoryId      | int    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## Ingredients
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| name           | string    | not null, unique      |
| measurement_unit     | string    | not null              |
| amount    | string    | not null, unique      |
| recipeId           | int    | not null              |

## Instructions
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| specification           | string    | not null, unique      |
| listOrder     | string    | not null              |
| recipeId    | int    | not null, unique      |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |