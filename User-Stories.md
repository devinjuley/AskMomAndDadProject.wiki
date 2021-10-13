# User Stories

**** Splash page: login form and include sign up button ****

## Sign Up 
### User Story
* As a User, I want to create an account so I can use the website.
### Acceptance Criteria
* A link/button appears on the splash page for Sign Up
* Clicking the Sign Up button redirects the User to a Sign Up form `/sign-up`
* User will need to fill out form fields: name, valid email, create new password, and confirm password
* After filling out form and clicking a Submit button, User account is created
* User is redirected to `\questions` page
* User's name is displayed at top of page to indicated User is logged in

## Login 
### User Story
* As a User, I want to login to my account so I can use the website.
### Acceptance Criteria
* When User visits the page, they are presented with the Splash page, which has the Login form 
* User will need to fill out form fields: valid email and password
* After filling out form and clicking a Submit button, User account is logged into
* User is redirected to `\questions` page
* User's name is displayed at top of page to indicated User is logged in

## Logout
### User Story
* As a User, I want to log out of my account when I am done using the website.
### Acceptance Criteria
* A link/button on header can be clicked to Logout of User's account
* User is redirected to `\login\` splash page

## Demo User
### User Story
* As a User, I want to bypass the sign up process and be able to use the website's full functionality.
### Acceptance Criteria
* A link/button on header can be clicked to Login as a Demo User
* User is redirected to `\questions` page
* The name "Demo User" is displayed at top of page to indicated Demo User is logged in



------------------------------
# Questions, Answers, & Comments
## Create (POST)
### User Story
* As a Logged-in User, I want to create a post so I can ask advice and/or receive feedback
### Acceptance Criteria
* Posting Questions
  * A link/button is displayed on the header for asking questions
  *   
* Answering Questions
* Commenting on Answers

## View (GET)
### User Story
* As a Logged-in User, I want to view posts so I can read and interact with the questions and advice given
### Acceptance Criteria

## Update (PUT)
### User Story
* As a Logged-in User, I want to be able to edit my posts so that I can fix any errors I made
### Acceptance Criteria

## Delete (DELETE)
### User Story
* As a Logged-in User, I want to be able to delete my posts so that when I realize I shouldn't have publicly said something, I can easily remove it
### Acceptance Criteria



## Questions
### Create Questions
* As a logged in user, I want to be able to post a new Question.
* When I'm on the /new-question page:
  * I can write and submit a new Question.
    * So that I can ask advice and receive feedback.

### View Questions
* As a logged in user, I want to be able to view a selection of the most recent questions.
* When I'm on the `/questions` page:
  * I can view all questions asked (or view most recent 10 questions asked, and click to see more).
    * So that I can read and interact with the questions and advice given.
* As a logged in user, I want to be able to view a specific question and its associated answers/comments.
* When I'm on the `/questions/:id` page:
  * I can view the content of the question, as well as the associated answers.
    * So that I can read and interact with the questions and advice given, and add my own answers/comments in the comments.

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

