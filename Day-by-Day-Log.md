## Day 1
Today we didn't write any code! Instead, we spent some time deciding on how we'd work together as a team (e.g when standups and retros would be, what we all expected to get out of it etc).

We then used Miro to mind-map our ideas for the features we'd like the app to have, before investigating apps that perform parallel functions (e.g Anime Planet, GoodReads). We discussed the real need for an app that could be used to track all of your watch projects, especially with a focus on having good UI/UX, which many out dated tracking & reviewing apps lack. 

We then proceeded to start work on deciding what tech stack we'd want to use! Initially MERN was considered, as we knew we wanted to learn at least one new technology, and MERN is very popular. We quickly agreed that we'd want to use Postgresql over MongoDB, however - as after some research, it seemed that PSQL seemed to somewhat trump MongoDB - and we were already quite familiar with it. We also decided we initially wouldn't use React. This is because not everyone had had a chance to build dynamic web pages using Vanilla JS, and we were worried React would do too much for us. As such, we decided to still with vanilla JS - though we're keen to explore React components if any look like they're going to be useful.

We knew we wanted to use Node.js to run server side Javascript, and whilst we initially planned on writting custom routes, we decided it wouldn't be worth the time saved when compared to using a framework. We chose Express.js for our framework.

With the tech-stack decided, we then proceeded to continue our planning stage - writing the user stories we thought would be necessary for a MVP. We used these user stories to then finally create a Trello board and start generating tickets. With Trello in place, we created the repository for our project, and initialized Jest using Yarn as our package manager. We then divvied out tickets, ready to crack on during day two. 

## Day 2.
- Creating routes
- Feature testing
- Feature testing to auto start up a server
- Deciding on an ORM
sequelize model:create --name Classroom --attributes class_name:string
