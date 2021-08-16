## User Navigation
GET `/`  
> Navigates user to the home page of the application  

GET `/signup`  
> Navigates user to the registration page and renders a form  

GET `/login`  
> Navigates user to the login page and renders a form  

GET `/users/:id`  
> Navigates user to specific user's page to view any events they've rsvp'd to, venues they've created, or groups they are a part of 

GET `/profile`  
> Navigates user to their own user page  

## Creating

POST `/users/signup`
> Submit the user registration form to create a new user

POST `/users/login`
> Submit the user login form to log in and create a session

POST `/questions/:id/answers`
> Submit an answer to a specific question which will dynamically be added to the answers list

POST `/questions/:id/comments`
> Submit an comment to a specific question which will dynamically be added to the comments list

POST `answers/:id/comments`
> Submit an comment to a specific answer which will dynamically be added to the comments list

## Reading (DO NOT IMPLEMENT YET)
GET `/questions/:id/answers`
> Returns a json of all answers associated with that question

GET `/questions/:id/comments`
> Returns a json of all comments associated with that question

GET `/answers/:id/comments`
> Returns a json of all comments associated with that answer

## Updating

PUT `/questions/:id`
> Used to dynamically alter any of the question's attributes (question, details, votes, etc) with a JSON request

PUT `/answers/:id`
> Used to dynamically alter any of the answer's attributes (answer, votes, etc) with a JSON request

PUT `/comments/:id`
> Used to dynamically alter any of the comment's attributes (comment, votes, etc) with a JSON request

## Deleting

DELETE `/questions/:id`
> Used to delete and dynamically remove a question

DELETE `/answers/:id`
> Used to delete and dynamically remove an answer from a question

DELETE `/comments/:id`
> Used to delete and dynamically remove a comment from a question or answer

## Questions
GET `/questions`
> Navigates user to the questions page to view top questions

GET `/questions/:id`
> Navigates user to a specific question page with associated answers and comments
> Redirected to this page upon submission of a question

GET `/questions/new`
> Navigates user to a page with a form to ask a question

## Tags
GET `/tags`
> Navigates user to the tags page to view all of the tags on the application, sorted by popularity

GET `/tags/:id`
> Navigates user to a specific tag's page to view any associated questions