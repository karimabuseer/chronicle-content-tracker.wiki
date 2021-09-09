## Routes

### Overview

Routes allow us to connect pages and elements on pages together. When writing routes it is important to adhere to RESTful conventions, which allow the code to be architecturally sound. A primary use for our user routes is to allow user profiles to be created, updated, read and deleted. These routes also need to then send this information to a database where it can be stored. Before writing any of these routes we made sure to create feature tests for them, using Jest and Puppeteer.

### Technologies used

- Express
- Node.js
- Postgres 
- JavaScript
- Sequelize 
- Jest
- Puppeteer
- Passport 

### Implementation 

- The first thing we did was plan out our routes using diagrams so that we could visualise the network flow and the types of requests that we would need to send.
- Next, we used the Express generate command to set up the appropriate directories and files for our MVC in book routes. (Subsequent route files were also set up for users by default with the express command.)
- We made sure that we had the correct routes in our app file and in our routes file.
- Next we made the view with a form to submit data for user sign up (email, username and password.)
- We then linked the submit button to the RESTful '/new' route.
- Now that our routes allowed us to submit params as a POST request, we now needed the data to be saved to a database.
- To do this we had to use a ORM (object relational mapping) tool so that we could wrap our data in objects and push them to the database.
- We used Sequelize for this.
- We followed the docs and began by setting up our migrations and assigning user roles in our config files.
- Then we charted out the relationships between the different databases and the foreign keys.
- Next we added methods to our controllers, such as add (pushes our params into the database), and verify (checks database for correct params.)

### Authentication

- To authenticate requests, Passport was used as middleware for Express and Node.js. The "passport-local" strategy was chosen which conveniently integrates username and password authentication into the application.
- Passport was added to the dependencies.

### Next Steps

- We then need to set up a route to user profile pages, where users can update their information, view other users or delete their account.


