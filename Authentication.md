## Authentication and Authorization System Wiki
This documentation provides an overview of the authentication and authorization system implemented in the project. The system handles user authentication, user signup, and user logout functionalities using JSON Web Tokens (JWT).

***

> Authentication Routes (auth.js)
* POST /login

Endpoint for user login.
Calls the login function from the auth controller to authenticate users.
Requires email and password in the request body.
* POST /signup

Endpoint for user signup.
Calls the signup function from the auth controller to register new users.
Requires user details like username, email, password, role, skills, interests, and materials in the request body.
* DELETE /logout

Endpoint for user logout.
Calls the logout function from the auth controller to invalidate the user's token and log them out.
Requires authentication using JWT.
Auth Controller (auth.controller.js)
The auth controller contains functions for handling user authentication, user signup, and user logout:

***

login: Function to authenticate users based on email and password.
signup: Function to register new users with hashed passwords.
logout: Function to invalidate user tokens and log them out.