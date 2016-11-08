Deadline: November 9th 2016

##Release notes
We have implemented all core use cases, some of which to a certain extent (details are specified below). There are automated tests that verify the application's core functionality and cover use cases number 2 fully and numbers 1, 4 and 5 partially. 
We use CircleCI as our continuous integration environment, which has been running throughout the iteration. 
All of the requirements can be seen on the [requirements page](https://github.com/pardiralli-dev/pardiralli/wiki/Requirements), detailed requirements as use cases can be seen on the [use cases page](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases).
The task descriptions and assignments for the final iteration can be seen in the [scope table](https://github.com/pardiralli-dev/pardiralli/wiki/Project-Plan#scope).

**Important note.** Selenium automated tests are passing and failing in mysterious ways (for example they will pass locally but fail with CircleCI). One of the SearchController tests is being ignored (because CircleCI...) but is covered by another test.

###Search page
[Link](http://pardiralli.herokuapp.com/search)

On the search page the admin can do 2 types of queries:
* They can search an item's (a bought duck's) owner by the ID (serial number) of the item.
* They can form a complex query to search for items and their information by entering the owner's first name, last name, phone number and the buyer's email.

**Note.** When the admin presses the 'Otsi!' button without entering any information, all of the items bought during the race, which start date is marked in the 'Alguskuupäev' field, will be displayed. 
When the admin enters partial information (some fields are left empty or the information is entered partially), items with similar data to the admin's input are displayed.

Example race for testing is 08-11-2016.

Related use cases, that have been implemented: nr [2](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-2).

For this iteration we have done the following:
* Added AJAX support: if JavaScript is present then the querying will be done with AJAX. That is, the results will be updated dynamically when the user scrolls down.

**Tests**
* AJAX workflow is tested with Selenium tests.
* Tests that check if all important HTML ID's are present, are done with Spring's built-in tools.
* Tests for database methods are in place.

**Known bugs**
* AJAX testing creates duplicates in the results table. We have not managed to correct it manually and are not sure about the magnitude of the problem.

###Insertion page
[Link](http://pardiralli.herokuapp.com/insert)

On the insertion page the admin can enter bought items' information into the database by entering the item's (or items', if the buyer bought several items at once for the owner) owner's first name, last name, phone number, the number of bought items, the donation amount (in euros) for one item and the buyer's email address.

Related use case: [nr 4](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-4). 

For this iteration we have done the following:
* Created HTML to insert items into the database.
* The form's input is being validated by Javax validation constraints. 
* Implemented logic for inserting items into the database.

**Tests**
* Check that HTML ID's are present.

**Known bugs**
* Logic is not yet fully implemented -- serial numbers are not yet generated for the inserted items.

###Statistics page
[Link](http://pardiralli.herokuapp.com/statistics)

On the statistics page, a default chart with the number of bought ducks and amount of donations during a default time period (usually the last race) is displayed. The admin can then pick arbitrary dates to view statistics during the chosen time period. The admin can also see instructions on how to view the statistics about the amount of visits on the main page during an chosen time period. 
On the bottom of the page the admin can export the statistics (number of bought ducks and amount of donations during the picked time period) in a CSV file. 

Related use cases, that have been implemented: [nr 3](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-3), [nr 5](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-5). 

For this iteration we have done the following:
* Calculating statistics (number of bought ducks and amount of donations) given a time period and displaying the information on a graph.
* Added Google Analytics tracker code to the web store's main page to monitor the amount of visits in a certain time period. The user can access this information by using a specially created Google account, the details for which are visible on the statistics page.
* Added the functionality which enables the user to export said statistics given a certain time period in a CSV file and download this file.

**Tests**
* Default graph displaying and the method for getting default dates are tested.
* There are currently no tests for exporting the statistics as a CSV file.

**Known bugs**
* When a user exports statistics in a file, it is not checked whether the file is empty and is downloaded regardless. The file will be empty if the user has not chosen any kinds of statistics they wish to download.
* Error messages are not displayed if the admin enters faulty dates (for example, if the beginning date is after the finish date).
* Donation chart is currently not correctly displaying detailed information for the blue 'Müüdud parte' graph: when hovering over the dots on the graph, only the red graph's detailed information is displayed when the dots overlap.


###Main page
[Link](http://pardiralli.herokuapp.com)

On the main page, a regular user can enter the necessary purchase information and proceed to buy the items by clicking the 'Osta' button. 

Related use cases that have been implemented: nr [1](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-1). 

For this iteration we have:
* Implemented the main web store page where a user can insert their purchase information.
* User's input is verified and they are not allowed to proceed before they have entered valid information.
* After clicking the "Osta" button on the main page, they will be directed to an intermediary page where they are shown the purchase information they just inserted and can choose a bank link to pay with.
* The main page also shows the counters: the number of ducks that have been bought and the amount of money that has been donated alltogether during the current race.

**Tests**
* Basic HTML tests have been implemented for the main page.

**Known bugs**
* The functionality ([F4](https://github.com/pardiralli-dev/pardiralli/wiki/Requirements), [use case 1](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-1)) which allows the user to insert other people whose name the ducks will be assigned to is missing.
* Actual paying is not working right now as although the bank links have been implemented (see below), they have not yet been integrated into the main branch.

###Settings page
[Link](http://pardiralli.herokuapp.com/settings)

On the settings page the admin can close the ongoing race and thus disable buying in the webstore.

The following functionality for the settings page has been implemented:
* The admin can close a race. After they have pressed 'Sulge' button, the webstore on the main page is not visible anymore. After opening a new race on the settings page (by pressing the 'Ava' button), the webstore is visible again.

###Bank links

Related use cases: nr [1](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-1). 

Banklinks are not integrated since we're waiting for permission from the client to conduct test payments to their account. One bank allows payments to other accounts as well (which is actually very bad and insecure), we used this to test our prototype and distribute wealth amongst ourselves. This testing proved that it works as expected. All code regarding banklinks can be found on the ['banklink' branch](https://github.com/pardiralli-dev/pardiralli/tree/banklink). 

What remains to be done: proper (and secure) bank response handling including bank certificate validation, integration into the donation process and integration testing.

##Other notes
* We have discussed matters of the project with the client via Skype but no meetings have been held during this iteration.
* We have chosen to review the [ConsultationWeb application](https://github.com/JaanJanno/ConsultationWeb) for the peer reviews.
* What we still have to do:
    * E-mail confirmation to user after they have bought a duck.
    * Integrate bank links to the rest of the system.
    * Tests that cover all of the functionality.
    * Nice-looking UI.
    * Other minor tweaks and features and bugfixes.