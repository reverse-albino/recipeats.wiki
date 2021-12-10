# API Routes
  * This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Reviews
  * A logged in user can add/update/delete a review to a recipe with visible confirmation without causing a refresh/redirect
    ** POST /reviews/:id
    ** PATCH /reviews/:id
    ** DELETE /reviews/:id
## Ratings
  * A logged in user can add/update/delete a rating to a recipe with visible confirmation without causing a refresh/redirect
    ** POST /ratings/:id
    ** PATCH /ratings/:id
    ** DELETE /ratings/:id