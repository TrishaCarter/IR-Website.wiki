# Login Page

The login page currently includes options to log in with an email/password combination or through Google OAuth 2.0. As of now, signing in with the same email with both options will create two separate accounts.

## Email/Password

The option of logging in with an email and password requires creating an account on the sign-in page. Otherwise, our Firebase authentication will not recognize the account. An option will eventually be available to reset passwords.

## Google OAuth 2.0

The option of logging in with a Google account connects directly through Google OAuth and to our Firebase backend. It is an option to sign in with Google on both the login and sign-in pages; however, it is not required to visit the sign-in page first.

