## Routes

For the user sign up and login pages, we first had to create a new user route - accessed via **users/new** - which takes the user to a sign up page. Like most sign up pages, we needed a form for the users details and in order to increase productivity while making our code more readable, we decided to use Pug.js, a template engine that compiles to HTML and has a simplified syntax. This is easily done by adding a _layout.pug_ file consisting of a header and footer (read [this article](https://www.iamtimsmith.com/blog/using-the-pug-templating-engine-part-3-layouts/) for a detailed walkthrough). 

Now that we have the form, we can begin writing our test to check that the form is actually displayed on the page. Once this is done, we repeat the same steps for the login route and form.

