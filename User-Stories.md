# Login

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information. While not logged in, I will be able to land on the splash page and read about signing up.

## Questions

- Will the user enter a username or an email address to login?
  - User will login via email and password

-What routes should we use for login?
  -User will login via /login route

-Where should the user be redirected after login?
  - User will be redirected to the / homepage
-What happens if the user doesn't exist yet?
  - login form will fail and throw an error.
-What happens if the user enters the wrong password?
  - login form will fail and throw an error.

## Acceptance Criteria

1. Given that I'm a logged-out user and 
  - When I'm on the /login route
  - Then there will be a login form with an email and password field and a "Login" button to submit the form.

2. When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
  - Then I will see an error with the form.
3.  When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
  - Then I will see an error with the form.
4. When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
  - Then I will be redirected to the homepage at the / route.
5. Given that I am a logged-in user
  - When I refresh the homepage at the / route
  - Then I will still be logged in
6. Given that I am a logged-out user
  - When I try to navigate to the homepage at the / route
  - Then I can still search and view posts without being able to claim them.
# Signup

As an **unauthorized user**, I want to **be able to sign up for the website
via a signup form**, so that I can **access PlanIt**.

### Questions

- Will the user enter a username and an email address to signup?
  - User will enter their email address.
- Will we confirm their password during signup?
  - Yes
- What routes should we use for signup?
  - We'll use `/signup`
- Where should the user be redirected after signup?
  - After signing up they should be redirected to the landing page
- What happens if the user with the username or email already exists?
 - An error will appear on the form indicating those credentials are in use.
- What happens if the user enters the wrong password confirmation?
  - An error will appear on the form indicating the password confirmation didn't match the set password.

### Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and
   - **When** I'm on the `/signup` route
   - **Then** there will be a signup form with an email, username, and password
     field and a "Sign Up" button to submit the form.
2. **When** I try to fill out the form with an email or username that already
   exists with a valid password and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `User with that email or username already exists.`
3. **When** I try to fill out the form with a valid email, username, and
   password and press Enter or press the "Sign Up" button
   - **Then** I will be redirected to the homepage at the `/` route.
4. **Given** that I am a user that just signed up
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in

# Demo User

As a **first-time user who just wants to demo PlanIt**, I want to **be able to
try out the site with a demo user login via a single button click on the login
and signup form**, so that I can **access PlanIt without having to go through
the trouble of creating a new account**.

### Questions
- Will you need any personal information
  - No, the demo user button will act without any specific data

### Acceptance Criteria
1. **Given** That I'm an unauthorized user
**When** I click on the demo user button
**Then** I should be able to view and use the site using the Demo User credentials

# Logout

As a **logged-in user**, I want to **logout via a button on the navigation
bar**, so that I can **hide my account information to the rest of the users
on this device**.

### Questions
- Will the button be available in the navbar
  - Yes
- When the user logs out, where will they be directed?
  - Back to the landing page at `/`

### Acceptance Criteria
1. **Given** That I am a logged in user
**When** I click the logout button
**Then** I will be redirected back to the home page and my credentials won't be in use anymore

# Landing Page
As a **logged out user**, I want to **navigate to the landing page**, so that I can **view the signup and login buttons, read the about blurb about what PlanIt is and how to use it**.

### Questions
- What will the user see when navigating to the page?
  - The user will see a navbar which includes the sign up and login buttons. Beneath the bar will be the about the website section and how to use the application.

### Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and
   - **When** I navigate to the home page
   - **Then** I will see a login button, a sign up button, and a blurb about the site and a how to.

As a **logged in user**, I want to **navigate to the landing page**, so that I can **create a party, view parties i am hosting, view parties i am attending and items i am to bring**.

### Questions
- What will the user see when navigating to the page?
  - The user will see a navbar which has links around the website and a log out button.
- What will the home page display for the user?
  - The home page will display cards that have parties and items.

### Acceptance Criteria

1. **Given** that I'm a user who is logged in
   - **When** I navigate to the home page
   - **Then** I will see a navbar with links, and a blurb about the site.

# Post a Party
As a user, I want to be able to create a party for my friends and tell them what i need.

### Questions
- Will the the user need to be logged in to see their parties?
  - yes
- Will there be a limit to how many parties a user can post?
  -  No.
- How can a user post a party?
  - The user will enter a name, description, image, a start and end date/time, guests, items, location, and a submit button.

### Acceptance Criteria

1. **Given** that I'm a **logged-in user**, and
   - **When** I'm on the  route `/`
   - **Then** there will be a button to post a party

# Delete party
As a **logged-in user**, I want to be able to delete a party I posted.

### Questions
- What routes should use to post party?
  - '/planits'
- What routes should use to get a party?
  - '/planits/:id'
- What routes should use to delete a resource?
  - '/planits/:id'

### Acceptance Criteria

1. **Given** that I'm a user who is logged in and
   - **When** I'm on the route `GET /planits/:id`
   - **Then** there will be a button to delete the party

# View a party

As a **logged in user**, I want to be able to view the party details, so that I can **See if i want to signup for an item to bring and RSVP**.

### Questions

-What will the user see on the details page?
  - they will see the image for the party the host selected, the name of the party, the name of the user that posted it, the details, start and end date, location, guest list, and items that are needing to be signed up for .

### Acceptance Criteria
1. **Given** that I'm a user who is logged in and
   - **When** I'm on the `/planits/:id` route
   - **Then** there will be all of the details of the party as well as a button(form) to sign up for items to bring

# Splash page

as a user i want to be able to land on the splash page and read about the site.
as a user i want to be able to sign up or login from the splash page

### Questions

can i access a party without logging in?
-no.

