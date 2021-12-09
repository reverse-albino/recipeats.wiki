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

## My_Recipe_Journal
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| name           | string    | not null, unique      |
| userId     | int    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

* `user_id` references `users` table

## Recipe_List
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| myRecipeJournalId           | string    | not null, unique      |
| recipeId     | int    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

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

## Categories
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| name           | string    | not null, unique      |