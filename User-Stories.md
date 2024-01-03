# Users
Sign up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
* When I'm on the `/signup` page:
* I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
* I would like the website to log me in upon successful completion of the sign-up form.
* So that I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form:
* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
* So that I can try again without needing to refill forms I entered valid data into.

Log in 
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* When I'm on the `/login` page:
* I would like to be able to enter my email and password on a clearly laid out form.
* I would like the website to log me in upon successful completion of the lob-up form.
* So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-up form:
* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
* So that I can try again without needing to refill forms I entered valid data into.

Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
* When I'm on either the `/signup` or `/login` pages:
* I can click on a Demo User button to log me in and allow me access as a normal user.
* So that I can test the site's features and functionality without needing to stop and enter credentials.

Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
* While on any page of the site:
* I can log out of my account and be redirected to a page displaying recent FauxTweets.
* So that I can easily log out to keep my information secure.

# 1. Notebooks
View Notebooks
* As a user, I want to easily view a list of all my notebooks for quick navigation.
* When I'm on the `/notebooks` page, a list of all user notebooks will be displayed.
* When I'm on the `/notebooks/:id` page, the contents of a specific notebook will be displayed.

Create Notebooks
* As a user, I want to create new notebooks with distinct titles for efficient organization.
* When I'm on the `/notebooks/create` page, I can create and submit new Notebooks.

Update Notebooks
* As a user, I want to modify the titles or contents of my existing notebooks for flexibility.
* When I'm on the `/notebooks/:id` page, I can update my existing Notebooks.

Delete Notebooks
* As a user, I want to delete unnecessary notebooks to maintain a clutter-free workspace.
* When I'm on the `/notebooks/:id` page, I can delete my existing Notebooks.

# 2. Notes

View Notes
* As a user, I want to view a list of all notes within a selected notebook for quick reference.
* When I'm on the `/notes` page, a list of all user notes will be displayed.
* When I'm on the `/notes/:id` page, the contents of a specific note will be displayed.

Create Notes
As a user, I want to create new notes within specific notebooks for organized content.
* When I'm on the `/notes/create` page, I can create and submit new Notes.

Update Notes
* As a user, I want to edit the content or details of my existing notes for accuracy.
* When I'm on the `/notes/:id` page, I can update my Notes.

Delete Notes
* As a user, I want to delete outdated or unnecessary notes to keep my workspace tidy.
* When I'm on the `/notes/:id` page, I can delete my existing Notebooks.

