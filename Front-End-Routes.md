## `/` 
### Splash Page (Login)
This page displays a login form with the ability to redirect to a signup form
* GET `/`
* GET `/users/signup`
* POST `/users/login`

## `/users/signup` 
### Signup Page
This page displays a signup form with the ability to redirect to a login form
* GET `/users/signup`
* GET `/`
* POST `/user/signup`

## `/questions` 
### Feed
This page displays all questions 
* GET `/questions`
* GET `/questions/:id` 
* GET `/questions/new`
* POST `/questions/new`

## `/questions/:id` 
### Specific Question
This page displays a specific question with all answers related to it
* GET `/questions/:id` 
* GET `/answers/:id/comments` 
* GET `/answers/new`
* POST `/answers/new`

## `/answers/:id/comments` 
### Specific Answer
This page displays a specific answer with all comments related to it
* GET `/answers/:id/comments`
* GET `/comments/new`
* POST `/comments/new`

## `/categories` 
### List of Categories
This page displays a list of all the categories that when clicked on will display all questions related to those categories
* GET `/categories` 
* GET `/categories/:id/questions` all questions from a specific category

## `/questions/%word%` 
### Search results
This page displays a list of all questions that include the key words inputed into the search box
* GET `/questions/%word%`
* POST `/questions/%word%` 
* GET `/questions/:id` 

------------
## Navigation Bar
### features displayed on Navigation Bar
* GET `/questions/%word%` Search 
* GET `/` Logout Button
* GET `/categories` Categories Button

