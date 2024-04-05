# User Authentication/Authorization
### Definition
- Authentication is a process that verifies a user's identity.
- Authorization is a process that verifies a user's permissions.

# Auth0
### Definition
- Auth0 is a package/3rd party service that facilitates the process of user identity verification and authentication.

# How is this implemented?
## Frontend implementation
- The once the app is launched, the user is prompted with a page that says "Login/Signup" or the option to skip this process and "Continue without Login"

<img width="293" alt="image" src="https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/d8a0977a-d5ee-4f5e-a55b-141201fdfa19">

- Once the user taps on "Login/Setup", Auth0 redirects the users to a webpage for authentication.
- The user is able to use Email/Password authentication, or Google SSO.

<img width="293" alt="image" src="https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/61da4c28-c665-4fdf-86a7-e4164dd490cc">

## Backend implementation
- Domain, ClientID, and scope are all declared in MAUI program

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/3cdec0c5-ff46-4dfc-ba77-438604948222)
- The Auth0 client is called and uses a singleton to pass through data (ex. sessionTokens) to check if a user is signed in

- The WebAuthenticatorCallbackActivity allows the app to properly redirect during the application process

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/52c86afd-baa5-4e6b-b1e2-93a0f1b58709)

- The users are able to be modified and have authorization added if needed via Auth0 GUI on their webpage.
- This is also where metadata can be stored and accessed for users

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/e57f5cfd-a9fb-429c-b0d3-54280007c897)

# FocusFriends Backend Implementation
- After using the Auth0 authentication, the user's data is then saved to the FocusFriends backend server, and retreived via API calls.

![User Login Page Paths drawio editable drawio file.svg](https://github.com/ChrispyPeaches/FocusFriends/assets/26045099/51953f13-d26b-4539-8807-5fe0740cd541)

![GetUserLogin Mediatr Feature editable drawio file.svg](https://github.com/ChrispyPeaches/FocusFriends/assets/26045099/742c4f27-1af7-4a94-8166-efbb0d72f2cc)

![Tab Navigation Flow  editable drawio file.svg](https://github.com/ChrispyPeaches/FocusFriends/assets/26045099/3f1eb714-658b-4607-b9b1-d8b9c2a1a442)


# Purpose of sign in
- To be implemented -> All features will be locked behind the user sign in to properly keep track of data for social feature implementation.
- Users without an account will not be able to access any features besides the basic timer. 
- Authorization allows us to check which features users have unlocked 

# Skipping Authentication
If a user chooses to use the app without signing in, they will be unable to access the shop and social pages. This is enforced via a popup that cannot be dismissed by a click, and will force the user to choose between going to the timer page, or logging in. 

Image atteched:

<img width="293" alt="image" src="https://github.com/ChrispyPeaches/FocusFriends/assets/63073663/ffc062bc-df83-4c7c-94d7-04fed5aa04a8">

If the user selects "No thanks!"m they are brought to the timer page. If the user selects "Log in / Sign up!", they are brought to the login page.
