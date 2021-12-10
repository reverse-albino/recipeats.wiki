# Users
  ## Sign Up
    * As an unregistered user, I want to be able to sign up for the website via a sign-up form.
      ### Acceptance Criteria
        - [] A link/button appears in the navigation for Sign Up when not already signed in
        - [] When clicking the link/button the user is redirected to a sign up form.
        - [ ] After filling out the form and clicking a Submit button an account is created. 
        - [ ] A message is displayed to the user indicating that the account has been created. (optional)
        - [ ] The user is redirected to the home page
        - [ ] The navigation bar now displays a 'log out' button so the user knows they are logged in

  ## Log In (User)
    *** As a registered user, I want to be able to log into my account via a log-in form ***
      - [ ] A link/button appears in the navigation for Log In (only when not already logged in)
      - [ ] When clicking the link/button the user is redirected to a login form. 
      - [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
      - [ ] The user is redirected to the home page so they know they have been logged in
      - [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 

  ***Error handling Complete***
    **User Story**
    As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application. 
    **Acceptance Criteria**
      - [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
      - [ ] (Log In) A message is displayed to the end user indicating which fields are invalid. 
      - [ ] (Sign Up) If the username already exists, the signup form fails
      - [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid. 

