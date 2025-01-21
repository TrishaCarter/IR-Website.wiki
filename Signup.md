The sign-up page currently includes options to create an account with an email/password combination or through Google OAuth 2.0. As of now, creating an account for the same email with both options will create two separate accounts.

## Email/Password
The option of creating an account with an email and password requires a valid email. In the future, a feature will be implemented to authenticate email addresses. Passwords are currently required to be at least 6 characters long.

To properly create an account with an email and password, correctly type each into the appropriate inputs and click the "Create an Account" button. On successful login, the user will be redirected to the login page.

If the user is not successful in creating an account, they will not be redirected and the page will reload. In the future, errors will be displayed to users indicating the issue with creating their account.

## Google OAuth 2.0
The option of creating an account with a Google account connects directly through Google OAuth and to our Firebase backend. It is an option to sign in with Google on both the login and sign-in pages; however, it is not required to visit the sign-in page first.

When the "Sign in with Google" button is clicked, a popup window will appear that will give the user to select which Google account they wish to use. When the user selects their desired account, they will be redirected to their dashboard.