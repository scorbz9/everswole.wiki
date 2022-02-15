# User Stories


### Sign up
- As an unregistered user, I want to be able to sign up for a website via the sign up link
	- When I'm on that sign up page, I would like to add my username, email, and password
		* I would like the website to log me in upon a successful completion. 
            * When I enter invalid information in the signup form, I would like the website to inform me of the validations I failed to pass 
            

### Login

 - As a registered user, I would like to be able to login via the login form.
	 - When I'm on the login page
        * I would like to enter my username and password
            * I would like the website to log me in
- As a registered user using invalid data
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with valid entries except my password

### Demo User (admin)
 - As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in
    - When I'm on either the /signup or /login pages
        - I can click on a Demo User button to log me in and allow me access as an admin user to give me access to all CRUD functions
           * So that I can test the site's features and functionality without needing to stop and enter credentials

### Log Out
     
 * As a logged in user, I want to log out via an easy to find log out button on the navigation bar
	 * While on any page of the site
		 * I can log out of my account and be redirected to the splash page for unauthenticated users
			 * So that I can easily log out to keep my information secure

### User Home Page

 - As a logged in user, I would like to have a navigation bar
     * So that I can easily access my user information and previous workout splits

### Splits (CRUD)

- As a logged in user, I would like to be able to create a new workout split
     * So that I can plan the workouts I want to perform on each day for a given week

- As a logged in user, I would like be able to view the splits I've created, including the splits for the current week and past weeks
    * So that I can see what types of workouts I will be doing on given days, as well as view my past progress over the weeks

- As a logged in user, I want to be able to edit a workout split
    * So that I may update what workouts I perform on each day, in the event I change my mind about what workouts I will be doing, or I make a mistake

- As a logged in user, I want to be able to delete a workout split
    * So that I may recreate a split from the beginning if it becomes too difficult to edit, or I become ashamed of how weak I used to be and want to hide it from myself

### Days (CRUD)

- As a logged out user, I want to be able to access a list of workout days that I've created
    * So that I can see the types of workout days that are available to me to be added to a workout split

- As a logged in user, I would like be able to create new workout days
    * So that I can easily add new sets of exercises to a given split

- As a logged in user, I would like be able to edit workout days
    * So I can fix typos I may have accidentally left in a workout day, or change a workout day if I later change my mind about how a given day should look

- As a logged in user, I would like be able to delete workout days
    * So that I can get rid of workout days that I am no longer using

### Exercises (CRUD)
- As a logged in user, I would like to be able to view a list of available exercises to be added to a workout day
    * So that I can learn new exercises I haven't heard of and conveniently add them to a workout day

- As a logged in user, I want to be able to create a new exercise
    * So that I can add an exercise to the list of available exercises if the exercises I want to do are not already included in the app

- As a logged in user, I want to be able to edit exercise names
    * So that I can fix potential mistakes when creating new exercises

- As a logged in user, I want to be able to delete exercises
    * So that I can clear up room in my list of exercises in the event that I am no longer using an exercise
