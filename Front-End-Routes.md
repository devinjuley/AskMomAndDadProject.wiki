Home Page
* GET `/` Splash page
   * POST `/user/signup/` Signup page
   * POST `/user/login/` Login page

Viewing Questions 
* GET `/questions/` Feed "home" page
   * GET `/questions/:id/` a specific question with all answers
   * GET `/answers/:id/comments` Page with comments to a specific answer
* GET `/categories` Page with a list of categories
   * GET `/categories/:id/questions` all questions from a specific category

New Question, Answers, & Comments Forms 
* GET & POST `/questions/new` (page for creating question)
* GET & POST `/answers/new` (page for creating answers)
* GET & POST `/comments/new` (page for creating comments)