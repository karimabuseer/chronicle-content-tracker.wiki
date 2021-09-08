## Day 1
Today we didn't write any code! Instead, we spent some time deciding on how we'd work together as a team (e.g when standups and retros would be, what we all expected to get out of it etc).

We then used Miro to mind-map our ideas for the features we'd like the app to have, before investigating apps that perform parallel functions (e.g Anime Planet, GoodReads). We discussed the real need for an app that could be used to track all of your watch projects, especially with a focus on having good UI/UX, which many out dated tracking & reviewing apps lack. 

We then proceeded to start work on deciding what tech stack we'd want to use! Initially MERN was considered, as we knew we wanted to learn at least one new technology, and MERN is very popular. We quickly agreed that we'd want to use Postgresql over MongoDB, however - as after some research, it seemed that PSQL seemed to somewhat trump MongoDB - and we were already quite familiar with it. We also decided we initially wouldn't use React. This is because not everyone had had a chance to build dynamic web pages using Vanilla JS, and we were worried React would do too much for us. As such, we decided to still with vanilla JS - though we're keen to explore React components if any look like they're going to be useful.

We knew we wanted to use Node.js to run server side Javascript, and whilst we initially planned on writting custom routes, we decided it wouldn't be worth the time saved when compared to using a framework. We chose Express.js for our framework.

With the tech-stack decided, we then proceeded to continue our planning stage - writing the user stories we thought would be necessary for a MVP. We used these user stories to then finally create a Trello board and start generating tickets. With Trello in place, we created the repository for our project, and initialized Jest using Yarn as our package manager. We then divvied out tickets, ready to crack on during day two. 

## Day 2.
As day two started, we knew that our main focus would be to get our primaryroutes in place. We started with some personal learning in the morning to see how Express treated routes, alongside ironing out some mock ups. We then did a group session where we mobbed creatimg the home route using express, so we could all get a feel of how we should go about it. We were about to split into two teams to create further routes when we realised - we hadn't written a feature test to ensure our home route worked! After a cursory search showed that Jest's Snapshotting might require some tweaking to serve us in this instance, we decided to look for alternative solutions. 

After a brief break where we all had time to research and decide on a suitable framework, we settled on Puppeteer - a Google developed Jest extension. We set it up, and managed to succesfully test our home route. We then split into the two teams; one created the index route for books. The second did the same for users. The latter team went on to develop CRUD routes for users, whereas the former proceeded to investigate an appropriate ORM to serve the CRUD routes being created. We settled on Sequelize, and created the migrations and models using the following commands (with the table names and column names being informed by the CRC cards we had made on the prior day). The following commands helped us create what we needed: 
`- sequelize model:create --name user --attributes user_name:string,email:string,encrypted_password:string`

`- sequelize model:create --name users_books --attributes user_id:integer,book_id:integer,status:string,rating:integer`

`- sequelize model:create --name books --attributes book_title:string,book_author:string,book_genre:string,book_isbn:integer,publishing_date:date,cover_art:string`


We then decided to call it a day, with a few things on the agenda. Primarily, for day 3 we wanted an MVP sorted - which meant creating a database, linking it to our CRUD routes and creating CRUD routes for books.

## Day 3
- Made changes to table names
- Created CRUD routes
- Created signup etc mockups
- Made route
- Made other route