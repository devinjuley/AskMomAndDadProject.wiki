## Set up code
### _Everyone_
* Set up Express
* Set up Sequelize
* Set up Pug
* Set up all the Express middlewares
* Users table migration
* Users table model validation
* (Make a few examples)
  * 2 questions
    * 2 answers
      * 2 comments
* Users table seeding
* Determine a convention for naming JavaScript script files and where they should be stored
* Determine a convention for naming CSS files and where they should be stored

## Authentication
### _Everyone_
* Log In Page
* Sign Up Page
* Home page with Log Out Button

Here's a recommendation of how to break up each of the authentication User Stories into tasks:
* Create any API routes that you need for this feature
* Create the Pug template for the basic HTML structure
* Make the HTML page interactive with JavaScript files
* Connect any JavaScript files to be loaded with the HTML page
* Style the HTML page with CSS files
* Connect any CSS files created to the HTML page

# Individual tasks
## Navigation Bar
* icons and headers
* Buttons
  * Home `/`
  * categories `/categories`
  * Ask question `/questions/new`
  * search `/questions/%word%`
  * Display user name
  * logout `/`
## Questions Feed `/questions`
* Displaying all questions
* Click on specific question `/questions/:id`
## Question & Answers to Question `/questions/:id`
* Displaying question and all answers
* Button: new answer `/answers/new`
* Click on specific answer `/answers/:id/comments` 
## Comments to Answers `/answers/:id/comments`
* Displaying answer and all comments
* Button: new comment `/comments/new`
## New post form (new questions/answers/comments)
* Displaying field forms 
* (for Question only) add new category feature
## Categories `/categories`
* Display different categories
* redirecting to `/categories/:id/questions`
## Search functionality
* ability to find in database questions related to search
## API DELETE & PUT functions
* use DOM manipulate and event listeners to edit/delete dynamically on the page

 