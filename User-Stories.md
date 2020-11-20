## Splashpage

As a **user that first comes to the website**, I want to **land on a home page with relevant links**, so that I can **easily find where to go next**.

### Questions
* What if a user has never heard of our website?
   * User will find a `Demo` button that will have a prefilled login for access to the website.
* What if I come to the website and have not created an account?
   * User will see a `Sign up` button in the navigation bar of the page.
   * `Sign Up` button will be highlighted/accented to stand out from the rest of the nav bar.
* What if I come to the website and am not logged in?
   * User will see a `Log In` button in the nav bar of the front splash page in order to log in to existing accounts.
* What if I come to the website and I've previously logged in during my current browsing session?
   * The website will store session IDs in the cookies of the website in order to have logins persist.
   * Users will be routed directly to their tasks list rather than the splash page.
* How long should the session token last?
   * The session token should expire 1 day after creation to protect the user's content.

### Acceptance Criteria
1. **Given** that I'm a logged-out user
   * **When** I'm on the `/` route
   * **Then** there will be a navigation bar with login, demo, and sign up buttons

2. **Given** that I'm a logged-in user
   * **When** I navigate to the `/` route
   * **Then** I will be redirected to the user's homepage

## Login

As **an existing user that's not logged in**, I want to **be directed to a login page**, so that I can **log in to my account**.

### Questions

- Will the user be instructed to enter a email address to log in?
  - A user can log in via Steam OAuth, email, or login via a demo account
- What if a user enters incorrect credentials?
  - A user will be notified that their credentials were not valid
- What if a user submits the log in form with empty fields?
  - A user will be notified of the error and be asked to provide valid inputs
- What route will be used for the login page?
  - A user will log in via the `/login` route
- Where should the user be redirected after successfully logging in?
  - A user will be redirected to the `/app` route, the homepage
- Will the user login use session-based or token-based authentication?
  - The application will use session-based authentication

### Acceptance Criteria

1. Given that I'm an existing user
   - When I'm on the /login route
   - Then there will be a log in form with an email/username field and a password field, a submit button, and an option to login via Steam OAuth
2. When I try to log in with incorrect credentials
   - Then I will be notified if one or more fields are not valid via an error message at the top of the form
3. When I try to log in with one or more empty fields
   - Then I will be instructed to provide valid inputs via an error message at the top of the form
4. When I try to log in with valid credentials and submit the form by clicking the "Log in" button
   - Then I will be redirected to the `/app` route – i.e. the homepage
5. Given that I'm a logged in user
   - When I click refresh on the homepage (`/app` route)
   - Then I will remain logged in

As a **a new user that's not registered**, I want to **be directed to a signup page**, so that I can **create an account**.

### Question:
* What info are we collecting from the user?
   * Sign up form will require firstName, lastName, email, username, password
* Where should the user be redirected after sign-up?
   * The  Home Page(`/app` route)
* What happens if the user has signed up previously?
   * A prompt is given that user with email/username already exists
* What are the password requirements?
   * Min 8 character length with Lower/Uppercase letters and at least one number.
* What if I failed a creation attempt?
   * The user's filled out fields will keep the placeholder values that they previously submitted.
   * The user will be notified which field has an error with appropriate error messages.

### Acceptance Criteria:
* **Given** that I’m a new user
   * **When** I click sign-up
   * **Then** I will be prompted to enter info on form, create an account via Steam OAuth, or check out Demo.
* **When** I click on the submit button.
   * **Then** redirected to `/app` route
* **When** trying to fill out the form existing user and press submit button
   * **Then** at the bottom of the form I will see a red message “User already exists”
* **When** created password doesn’t meet specified requirements 
   * **Then** user will see an error message “Not a valid password” will be displayed

## Demo User

As a **potential new user**, I want to **login without supplying my personal information**, so that I can **preview the features of the website**.

### Questions
* What will happen when I click on the demo user button?
   * User will be routed to the login page with the values pre-filled with the login credentials for `Demo User`
* What will the demo user see when they log in?
   * The demo user's account will see an example of a task list with all functional features
   * The demo user's account will have a list for work and personal.

### Acceptance Criteria
1. **Given** that I'm not logged in
   * **When** I click the `Demo` link in the nav bar
   * **Then** I will be rerouted to the `/login` path with the login form filled in for a demo user account

2. **Given** I've selected to login as a demo user
   * **When** I click login
   * **Then** I will be redirected to the `/app` route with the contents of a demo user shown.

## Logout

As a **logged in user**, I want to **log out of my account**, so that I can **remove access to my account details – including my tasks – to other users on the device**.

### Questions

- How will a user be able to log out?
  - A user will be able to access a log out button on the navigation bar at the top of the page
- Where should the user be redirected after successfully logging out?
  - A user will be redirected to the `/` route, the splashpage
- What will happen to the user's session when he/she successfully logs out?
  - The user's session will end when it logs out, therefore its privileges will expire
- What if the user hits the backspace button after successfully logging out?
  - Given that the user's privileges expired after logging out, he/she will be redirected to the `/login` route

### Acceptance Criteria

1. Given that I'm a logged in user
   - When I'm on the `/app` route
   - Then there will be a navigation bar at the top that will include a log out button for the user to click
2. Given that I'm a user that has recently logged out
   - When I try to click the back button to go to the previous page (`/app` route)
   - Then I will be redirected to the `/login` route, as my session expired when I logged out

##App Page
As a **logged-in user***, I want to **see an app page with updates, my libraries, what my friends are doing (stretch goal?), and other relevant information** so I can **browse the different features of the website**.

###Questions

- How will a user navigate the website?
    - A user can click on any of the links in the navigation bar, or on the information summaries on the homepage
- [Other stuff?]

###Acceptance criteria
