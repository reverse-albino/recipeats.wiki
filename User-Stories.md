# Users
  ## Sign Up
  * As an unregistered user, I want to be able to sign up for the website via a sign-up form.

       - [ ] A link/button appears in the navigation for Sign Up when not already signed in
       - [ ] When clicking the link/button the user is redirected to a sign up form.
       - [ ] After filling out the form and clicking a Submit button an account is created. 
       - [ ] A message is displayed to the user indicating that the account has been created. (optional)
       - [ ] The user is redirected to the home page
       - [ ] The navigation bar now displays a 'log out' button so the user knows they are logged in


  ## Log In (User)
  * As a registered user, I want to be able to log into my account via a log-in form

       - [ ] A link/button appears in the navigation for Log In (only when not already logged in)
       - [ ] When clicking the link/button the user is redirected to a login form. 
       - [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
       - [ ] The user is redirected to the home page so they know they have been logged in
       - [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 
       - [ ] A link is also displayed for users who don't have an account so they can sign up 


  ## Error Handling
  * As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application. 

       - [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
       - [ ] (Log In) A message is displayed to the end user indicating which fields are invalid. 
       - [ ] (Sign Up) If the username already exists, the signup form fails
       - [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid. 

  * As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 

       - [ ] A link/button appears in the navigation for Log Out (only when logged in)   
       - [ ] When clicking this button/link the session ends and the user is logged out. 
       - [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 


  ## Demo Login
  * As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form. 
 
       - [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (only when logged out)
       - [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
       - [ ] The user is redirected as if they successfully completed the Log In form.


  ## Styling
  * As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided. 

       - [ ] Sign up and Login forms have been styled appropriately. 


  ## Homepage ('/')
  * As a user, I want to be able to view a list of recipes

       - [ ] I want to be able to click on a specific recipe and be redirected to that specific recipe's page


  ## Viewing All Recipes ('/recipes')
  * As a user, I want to be able to view a list of recipes in the database.

       - [ ] I want to be able to click on a specific recipe and be redirected to that specific recipe's page


  ## Viewing A Recipe ('/recipe/:id')
  * As a user, I would like to be able to see the specific recipe page, including a description, instructions, reviews, ratings, and add a recipe to my board

       - [ ] When I click on a recipe, it will bring me to the specific recipe page that has description, instructions, reviews, and ratings
       - [ ] When I press the button to add to a board, all my current boards will appear in a dropdown menu, where I can select which board to add it to and I will not be redirected. There will also be an option to create a new board, which will redirect me to the board page. This is also the only option that will appear if I have no boards
       - [ ] As a logged out user, if I try to add a recipe to my board, I want to be redirected to the log in page


  ## Leaving A Rating/Review ('/recipe/:id')
   * As a logged in user, I want to be able to leave a rating/review for a recipe

       - [ ] I would like to add/remove a recipe to/from my board on the recipe page when logged in
       - [ ] I would like to be able to add/update/remove a rating or review when logged in
       - [ ] If I try to leave a rating or review and I am logged out, I will receive an error message stating that I need to be logged in to do so with a link to sign up if I don't already have an account
       - [ ] If I am logged out and there is an error in submitting my rating/review, I want to see an error message


  ## Boards Page ('/boards')
  * ADD USER STORY HERE

       - [ ] As a logged in user, I want to be able to view all my boards
       - [ ] As a logged in user, I want to be able to create a recipe board where I can add recipes I'm interested in
       - [ ] As a logged in user, I want to be able to remove boards
       - [ ] As a logged in user, I want to be able to select a board and be redirected to that specific board page, where I can view all the recipes in that board


  ## Individual Board Page ('/boards/:id')
  * ADD USER STORY HERE

       - [ ] As a logged in user, I want to be able to view/remove all the recipes in the board
       - [ ] As a logged in user, if I click on a recipe in my board page, I want to be redirected to the individual recipe page