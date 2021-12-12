# User-facing Routes
## /login
### This page displays a log in form
    * GET /login
    * POST /login

## /signup  
### This page displays a signup form.
    * GET /signup
    * POST /signup

## /
### This page displays the home page, which contains a nav bar and a recipe list - ordered by most popular recipes.
    * GET /

## /recipes
  ### This page displays all of the recipes in the database - grouped by category. 
    * GET /recipes

## /recipes/:id
  ### This page displays all of the information for a specific recipe, including: title, image, instructions, ingredients, category, rating, and reviews. If the user is logged in, they will be able to add/edit/remove ratings and reviews here. 
    * GET /recipes/:id
    * POST /recipes/:id/ratings
    * POST /recipes/:id/reviews
    * POST /recipe_board/:id
    * PUT /ratings/:id
    * PUT /reviews/:id
    * DELETE /ratings/:id
    * DELETE /reviews/:id
    * DELETE /recipe-on-board/:id

## /boards
  ### This page displays all recipe boards for a specific logged in user. User will be able to create boards, view existing boards, and delete a board from this page.
    * GET /boards
    * POST /boards/:id
    * DELETE /boards/:id

## /boards/:id
  ### This page contains a specific recipe board for a user. Users are able to view all recipes on the board, and delete recipes from the board. 
    * GET /boards/:id
    * DELETE /recipe-on-board/:id

















 