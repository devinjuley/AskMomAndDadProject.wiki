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
* User is redirected to `/questions` page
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
  * There is a text box that the user can ask their question. 
  * There is also a drop-down menu in which the user can specify the category of their question. 
  * There is a submit button and a cancel button. 
* Answering Questions
  * Under each question, there is a button that reads 'answer'. If you click that, you can answer that question. 
* Commenting on Answers/Questions
  * Under each question, there is a button that reads 'comment'. If you click that, you can comment on that question. 
  * Under each answer, there is a button that reads 'comment'. If you click that, you can comment on that answer 

## View (GET) 
### User Story
* As a Logged-in User, I want to view posts so I can read and interact with the questions and advice given
### Acceptance Criteria
  * On `/questions` (feed), I should be able to scroll through the most recent questions. 
  * When I click on a specific question, it should redirect me to `/questions/:id` (a specific question) 
  * Underneath the specific question, all the answers will be displayed. 
  * There will also be a comments button underneath the question and each answer that if clicked on will display comments for each post.  
  * We should be able to view the categories for questions on the sidebar. 
  

## Update (PUT)
### User Story
* As a Logged-in User, I want to be able to edit my posts so that I can fix any errors I made
### Acceptance Criteria
  * As a user I will be able to click an edit button that is only authorized (visible) to me. I can change the contents of my post(question). 

## Delete (DELETE)
### User Story
* As a Logged-in User, I want to be able to delete my posts so that when I realize I shouldn't have publicly said something, I can easily remove it
### Acceptance Criteria
  *  As a user I will be able to click a delete button that is only authorized (visible) to me. I can delete the question as well as all the answers and comments attached to it. 


## Pages
* Splash page: signup button and login forum (`/`) 
* Sign Up: `/signup`
* Feed (Main Page): `/questions`
* Display feed by Question Category: `/questions/category/:id`
* Specific Question: `/questions/:id`
* Specific Questions list of Answers: `/questions/:id/answers`
* Specific Answer to a Question: `/questions/:id/answers/:id`
* Specific Answers list of comments: `/questions/:id/answers/:id/comments`


## Notes: 
* Flow
  * Questions > Answers
  * Questions > Comments
  * Answers > Comments 
* Question at the top
* Answers directly below specific question
* Comments only displayed when Comment button (displayed directly below specific Question or Answer) is clicked on 
* We're going to use DOM manipulation on editing and deleting any type of posts or comments... also whenever we want comment boxes to pop up. 
