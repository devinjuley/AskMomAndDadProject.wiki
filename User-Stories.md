# User Stories

**** Splash page `/`: signup & login form ****
## Login 
### User Story
* As a User, I want to login to my account so I can use the website.
### Acceptance Criteria
* Login form included on Splash page `/`
* User will need to fill out form fields: valid email and password
* After filling out form and clicking a Submit button, User account is logged into
* User is redirected to `/questions` page
* User's name is displayed at top of page to indicated User is logged in

## Sign Up 
### User Story
* As a User, I want to create an account so I can use the website.
### Acceptance Criteria
* Sign Up form can be accessed via Splash page `/` and redirected too Signup page `/users/signup`
* User will need to fill out form fields: name, valid email, create new password, and confirm password
* After filling out form and clicking a Submit button, User account is created
* User is redirected to `/questions` page
* User's name is displayed at top of page to indicated User is logged in


## Logout
### User Story
* As a User, I want to log out of my account when I am done using the website.
### Acceptance Criteria
* A link/button on header can be clicked to Logout of User's account
* User is redirected to Splash page `/`

## Demo User
### User Story
* As a User, I want to bypass the sign up process and be able to use the website's full functionality.
### Acceptance Criteria
* A link/button on header can be clicked to Login as a Demo User
* User is redirected to `/questions` page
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
* Under each answer there will be a comments button I can click on that will redirect me to `/answers/:id/comments`
  * Underneath the specific answer, all comments will be displayed.
* On the header there will be a categories button I can click on that will redirect me to `/categories`
  * When I click on a specific category, it will redirect me to `/categories/:id/questions`
  * I can view all the questions related to that category
  

## Update (PUT)
### User Story
* As a Logged-in User, I want to be able to edit my posts so that I can fix any errors I made
### Acceptance Criteria
* As a user I will be able to click an edit button that is only authorized (visible) to me, allowing me to change the contents of my post. 

## Delete (DELETE)
### User Story
* As a Logged-in User, I want to be able to delete my posts so that when I realize I shouldn't have publicly said something, I can easily remove it
### Acceptance Criteria
* As a user I will be able to click a delete button that is only authorized (visible) to me, allowing me to delete my post. 


## Pages
* Splash page: signup form and login forum (`/`) 
* Feed (Main Page): `/questions`
* Display feed by Question Category: `/category/:id/questions`
* Specific Question with list of Answers: `/questions/:id`
* Specific Answers list of comments: `/answers/:id/comments`


## Notes: 
* Flow
  * Questions > Answers
  * Questions > Comments
  * Answers > Comments 
* Question at the top
* Answers directly below specific question
* Comments only displayed when Comment button (displayed directly below specific Answer) is clicked on 
* We're going to use DOM manipulation on editing and deleting any type of posts or comments... also whenever we want comment boxes to pop up. 
