# User Stories

## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
* When I'm on the `/signup` page:
  * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the sign-up form.
* When I enter invalid data on the sign-up form: 
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* When I'm on the `/login` page:
  * I would like to be able to enter my email and password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the lob-up form.
* When I enter invalid data on the log-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages 
  * to allow me to visit the site as a guest without signing up or logging in.
* When I'm on either the `/signup` or `/login` pages:
  * I can click on a Demo User button to log me in and allow me access as a normal user.
    * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
* While on any page of the site:
  * I can log out of my account and be redirected to **splash page**.
    * So that I can easily log out to keep my information secure.


## Questions
### Create Questions
* As a logged in user, I want to be able to post a new Question.
* When I'm on the /new-question page:
  * I can write and submit a new Question.
    * So that I can ask advice and receive feedback.

### View Questions
* As a logged in out user, I want to be able to view a selection of the most recent Questions.
* When I'm on the `/questions` page:
  * I can view all Questions asked.
  * (optional) I can view most recent 10 Questions asked, and click to see more.
    * So that I can read and interact with the questions and advice given.
* As a logged in user, I want to be able to view a specific question and its associated answers and comments.
* When I'm on the `/questions/:id` page:
  * I can view the content of the question, as well as the associated answers and comments.
    * So that I can read and interact with the questions and advice given, and add my own answers and comments in the comments.

### Update Questions
* As a logged in user, I want to be able to edit my Question by clicking an Edit button associated with the Question.
* When I'm on the `/questions` or `/questions/:id` pages:
  * I can click "Edit" to make permanent changes to Questions I have posted.
    * So that I can fix any errors I make in my Questions.

### Delete Questions
* As a logged in user, I want to be able to delete my Questions by clicking a Delete button associated with the Question.
* When I'm on the `/questions` or `/questions/:id` pages:
  * I can click "Delete" to permanently delete a Question I have posted.
    * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Pages
* Splash page: signup button and login button: `/` 
* Sign Up: `/signup`
* Login: `/login`
* Feed: `/questions`
* Specific Question: `/questions/:id`
* Answers to Question: `/questions/:id/answers`
* Specific Answer: `/questions/:id/answers/:id`
* Comments to Answer: `/questions/:id/answers/:id/comments`

## Notes: 
* Questions > Answers, Answers > Comments 
* `/questions/:id/answers/:id/comments/:id`
* Question at the top
* Answers directly below specific question
* Comments only displayed when Answer is clicked on --> displayed directly below specific answer

