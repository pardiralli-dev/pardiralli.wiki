Deadline: December 5th 2016

# Release notes
We have covered all core [functional and non-functional requirements](https://github.com/pardiralli-dev/pardiralli/wiki/Requirements), with the exception of F5, details are specified below.  

**Important note.** As the private keys necessary for payment transactions are **not** on the domain http://pardiralli.herokuapp.com/ because we cannot store private keys openly, this domain should be used for testing **all other functionalities except for payment**. For testing donating and the functionalities of the main page, web store, please use this domain: http://pardiralli-heroku.herokuapp.com, where the private keys are stored. The other functionalities are tested on the previous domain because we could not get one banklink to work with authentication. 

In addition to the previous iteration, we have done the following.

###Banklinks are implemented on this page: http://pardiralli-heroku.herokuapp.com/.

For testing purposes, we have hardcoded the payment transaction sum to always be 0.01 euros, whatever the donation sum chosen by the buyer.

A regular user can add new owners by clicking the "Lisa omanik" button in the right upper corner of the page. Another "bubble" for entering the required owner's information will appear. The field "Summa", the total amount of the donation, changes according to the number of ducks and their prices chosen by the buyer. In the "Maksja andmed" bubble the buyer can enter their email. Then they will tick the "Nõustun kasutustingimustega" box to agree to the terms and conditions of Pardiralli and click on the "Anneta" button to proceed to the confirmation page, where the purchase information is shown and the user can click on a banklink. After a successful transaction the user is directed to a page where their purchase information is displayed with the transaction ID ("Tehingu nr"). 

**Important note.** Currently we have a working mail system to send confirmation emails but we cannot use it as Google has blocked Heroku. 

###The web application style has been changed for all pages.

###All administrating user pages ([statistics page](http://pardiralli.herokuapp.com/statistics), [search page](http://pardiralli.herokuapp.com/search), [settings page](http://pardiralli.herokuapp.com/settings) and [insertion page](http://pardiralli.herokuapp.com/insert)) require authentication.

For testing purposes the current username is **part** and the password **donald**. 

Admin can log in by either going to an admin page, where authentication is required before accessing its content or going to the [main page](http://pardiralli.herokuapp.com/) and clicking on the "Logi sisse" button on the top right corner of the page. Then, while on the admin pages, the user can click on the "Logi välja" button on the top right corner of the page to log out. 

###The opening and closing a race is now done on the [settings page](http://pardiralli.herokuapp.com/settings).

When the admin tries to enter a race when another race is currently opened, an error message is displayed and entering is prohibited. Information about the current race is also shown on the page. When clicking on the name of the race, a chart similar to the one on the [statistics page](http://pardiralli.herokuapp.com/statistics) is displayed. The additional information about the race is under "Täpsustus". A race can be opened by clicking the "Ava" button and closed by clicking the "Sulge" button. 


# Other notes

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