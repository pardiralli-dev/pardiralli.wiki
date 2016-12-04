Deadline: December 5th 2016

# Release notes
We have covered all core functional and non-functional requirements, with the exception of [F5](https://github.com/pardiralli-dev/pardiralli/wiki/Requirements), details are specified below.  
** Important note.** Currently the working application is on [this](http://pardiralli-heroku.herokuapp.com/) domain and all functionality should be tested here as the previous domain does not have the private keys necessary for the buying process to work.

In addition to the previous iteration, we have done the following.

**Banklinks are implemented and the [web store page ](http://pardiralli-heroku.herokuapp.com/) is in place.**

A regular user can add new owners by clicking the "Lisa omanik" button in the right upper corner of the page. Another "bubble" for entering the required owner's information will appear. The field "Summa", the total amount of the donation, changes according to the number of ducks and their prices chosen by the buyer. In the "Maksja andmed" bubble the buyer can enter their email. Then they will tick the "Nõustun kasutustingimustega" box to agree to the terms and conditions of Pardiralli and click on the "Anneta" button to proceed to the confirmation page, where the purchase information is shown and the user can click on a banklink. 

**Important note.** Currently we have a working mail system to send confirmation emails but we cannot use it as Google has blocked Heroku. 

**The web application style has been changed for all pages.**

**All administrating user pages ([statistics page](http://pardiralli-heroku.herokuapp.com/statistics), [search page](http://pardiralli-heroku.herokuapp.com/search), [settings page](http://pardiralli-heroku.herokuapp.com/settings) and [insertion page](http://pardiralli-heroku.herokuapp.com/insert)) require authentication.**

For testing purposes the current username is **part** and the password **donald**. 
**Note.** Currently the login and logout buttons in the top right corner of the pages are not working, authentication is done when the user goes to an admin page. 

**The opening and closing a race is now done on the [settings page](http://pardiralli-heroku.herokuapp.com/settings).**

When the admin tries to enter a race when another race is currently opened, an error message is displayed and entering is prohibited. Information about the current race is also shown on the page. When clicking on the name of the race, a chart similar to the one on the ([statistics page](http://pardiralli-heroku.herokuapp.com/statistics) is displayed. The additional information about the race is under "Täpsustus". The race can be closed by clicking on the "Sulge" button. By closing the race, the web store is also closed. 


# Comments

## Build process

The bash script for building and running the project can be seen on the [README](https://github.com/pardiralli-dev/pardiralli/blob/master/README.md) page.

## Automated tests

We have fully automated tests present in the _test_ folder.

## Verifying non-functional requirements

Our verifications can be found here: [link](https://github.com/pardiralli-dev/pardiralli/wiki/Non-functional-requirements-verification). Manual testing of our functional requirements can be found here: [link](https://github.com/pardiralli-dev/pardiralli/wiki/Tests).

## Continuous integration

We still use CircleCI continuously and successfully.

## Response to the review

Our response to the [peer review we were written](https://github.com/leelokas/vacation_tracker/wiki/Peer-review) can be found here: [link](https://github.com/pardiralli-dev/pardiralli/wiki/Peer-Review-Response). 

## Collaboration infrastructure

We still use GitHub successfully and regularly.