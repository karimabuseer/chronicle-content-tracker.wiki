## Routes

### Implementation 

To create routes we used the Express generate command to set up the appropriate directories and files for our [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) in book routes. When writing routes we adhere to [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) conventions, meaning we will use conventional routes for Creating, Reading, Updating, and Destroying.
 
#### CRUD

**Create**

 For the user sign up and login pages, we first had to create a new user route - accessed via /users/new - which takes the user to a sign up page. Like most sign up pages, we needed a form for the user's details. To create views we are using Pug.js, a template engine that compiles to HTML and has a simplified syntax. This is easily done by adding a layout.pug file consisting of a header and footer (read [this article](https://www.iamtimsmith.com/blog/using-the-pug-templating-engine-part-3-layouts/) for a detailed walkthrough).
Now that we have the form, we can begin writing our test to check that the form is actually displayed on the page. Once this is done, we repeat the same steps for the login route - accessed via and form, with tests, of course.

The form is set up to send a POST request via /users, this data then needs to be saved to the database. We used Sequalize to set up the relationship (read about our setup [here](https://github.com/karimabuseer/chronicle-content-tracker/wiki/Database)). 
A method called add was added to the controller, which saves the data from the POST request to the database.

**Read** 

Authentication
To authenticate requests, Passport was used as middleware for Express and Node.js. The "passport-local" strategy was chosen which conveniently integrates username and password authentication into the application.

### Next Steps

- Set up a route to user profile pages, where users can update their information, view other users or delete their account.
