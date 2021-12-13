## Users
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique      |
| hashedPassword | string    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## Recipes
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| title           | string    | not null      |
| image           | string    | not null              |
| author          | string    | not null              |
| ratingId        | int    | not null              |
| reviewId       | int    | not null              |
| categoryId      | int    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

* `categoriesId` references `categories` table
* `reviewsId` references `reviews` table
* `ratingsId` references `ratings` table

## Ingredients
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| name           | string    | not null, unique      |
| measurementUnit     | string    | not null              |
| amount    | string    | not null     |
| recipeId           | int    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |
* `recipeId` references `Recipes` table


## Instructions
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| specification           | string    | not null, unique      |
| listOrder     | string    | not null              |
| recipeId    | int    | not null, unique      |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

* `recipes_id` references `recipes` table

## Recipe_Board
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| name           | string    | not null, unique      |
| userId     | int    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

* `user_id` references `users` table

## Recipes_On_Boards (JOIN)
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| recipeId        | int       | not null, unique      |
| boardId         | int       | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

* `recipe_id` references `recipe` table
* `board_id` references `recipe_board` table


## Reviews
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| text           | string    | not null, unique      |
| recipeId     | int    | not null              |
| userId     | int    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

* `user_id` references `users` table
* `recipes_id` references `recipes` table

## Ratings
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| value           | string    | not null, unique      |
| recipeId     | int    | not null              |
| userId     | int    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

* `user_id` references `users` table
* `recipes_id` references `recipes` table

## Categories
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| name           | string    | not null, unique      |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

