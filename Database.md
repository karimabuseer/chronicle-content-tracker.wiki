# Database
## Setup
We decided to use an ORM to interact with our database, and after some research we decided to use Sequelize. We installed the package to our project using npm, and then used our CRC cards to generate a list of what different tables would need. We were pleased to find that Sequelize had a command that would help us build both models and migrations in a single step. As such, we used the following commands to generate models and migrations for books, user_books and users:
`- sequelize model:create --name user --attributes user_name:string,email:string,encrypted_password:string`

`- sequelize model:create --name users_book --attributes user_id:integer,book_id:integer,status:string,rating:integer`

`- sequelize model:create --name book --attributes book_title:string,book_author:string,book_genre:string,book_isbn:integer,publishing_date:date,cover_art:string`
It's worth noting here that Sequelize by default pluralizes the name of the model when generating the tables (rather than doing this manually, it has a huge library of base + complements pairs, allowing it to enact non-regular pluralization. So if you were to make a model called 'Tooth', it would generate a migration for the creation of a corresponding table called 'Teeth'.

With the models made, we set about 
 
## Further Configuration