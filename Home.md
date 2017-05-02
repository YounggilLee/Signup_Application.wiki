Welcome to the Signup_Application wiki!

Application details,

The application needs a home page to allow user to login to the member's main page, 
or to go to registration form. When a user registers the signup form successfully, 
the user's information will be stored in database. When a registered user logins successfully,
the user is redirected to the member's main page. this main page shows a greeting message,
the member's profile, a link to logout and the list of all registered members.

- The user password is stored by encoding with BCrypt.
- Prepared statement 


Files details,

* ejd.sql -  data information 
* index.html - home page with login from
* Login.java - servlet(Controller)to allow user to login
* login.jsp - JSP(View)to allow user to login
* Register.java -  servlet(Controller)for the registration form page
* register.jsp - JSP(View)for the registration from page.
* MainPage.java - servlet(Controller)to render the member's main page
* mainPage.jsp - JSP(View)to render the member's main page
* logout.jsp - JSP(View)to allow user to logout
* registerResult.jsp - JSP(View) to notify user when the signup is completed(success/fail)
* User.java - JavaBean class(Model) to define user information
* UserDatabase.java - class(Model) to interact with user table in database