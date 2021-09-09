## CRUD

### Create
We started with an end-to-end test, which starts on the /books/new route, fills in a title and author field, and checks if those entries appear on the /book route. 

The first step was to add a books/new route, with a corresponding controller and view. To actually add a book, the entry into the form would have to be saved to the database. The logic for this is written in the books controller as an add method. Since the database was already set up, all that was needed was to link up the input to the correct database field. The add method is linked to the books/add route in the books router. The data from the form is sent as a post request to books/add, and the add method saves the entry to the database. The user is then redirected to books. Which at this point is of course not showing any books.

### READ
To show the books the data needs to be retrieved from the database. First, the database array has to be in a format that can be displayed on the page. To facilitate this, in the books/index controller all the entries are found, and each of their data values are taken and saved to a new array. This array is then sent to the view, where it can easily be displayed by iterating over each entry.
