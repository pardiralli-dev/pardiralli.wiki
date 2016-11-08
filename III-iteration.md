### III iteration
Deadline: November 7th 2016

### Release notes
We have implemented all core use cases, details are specified below. There are automated tests that verify the application's core functionality and cover use cases number ... 
We use CircleCI as out continuous integration environment, which has been running throughout the iteration. 
Detailed requirements can be seen on the [requirements page](https://github.com/pardiralli-dev/pardiralli/wiki/Requirements).

####Search page
Related use cases, that have been implemented: nr [2](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-2). 
For this iteration we have done the following:
* Added AJAX support: if JavaScript is present then the results querying will be done with AJAX. That is, the results will be updated dynamically when the user scrolls down.

**Tests**
* AJAX forkflow is tested with Selenium tests.
* Tests that check, if all important HTML id's are present, are done with Spring's built-in tools.
* Tests for database methods are in place.

**Known bugs**
* AJAX testing creates duplicates in the results table. We have not managed to redo it manually and are not sure about the magnitude of the problem.
* Tests that use Chrome on CircleCI will fail if there are problems with test database.

####Insertion page
For this iteration we have done the following:
* Created HTML to insert items into the database.
* Form is being checked.
* Implemented logic for inserting items into the database.

**Tests**
* Check that HTML id's are present.

**Known bugs**
* Logic is not yet fully implemented -- serial numbers are not yet generated for the inserted items.

####Statistics page
For this iteration we have done the following:
* Calculating statistics (number of bought ducks and amount of donations) given a time period and displaying the information on a graph.
* Added Google Analytics tracker code to the web store's main page to monitor the amount of visits in a certain time period. The user can access this information by ...

We have discussed matters of the project with the client via Skype but no meetings have been held during this iteration.