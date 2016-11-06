## Definitions

Please see our [glossary](https://github.com/pardiralli-dev/pardiralli/wiki/Glossary).

## Functional requirements

### _Regular users_

F1) Regular users must be able to purchase one or more items through the Pardiralli web store. <br />
[Use case](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-1)

F2) Swedbank, LHV, Nordea and SEB bank links are used for paying for the item(s). <br />
[Use case](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-1)

F3) Regular users must be able to pay either 5, 10, 25, 50 or 100 euros for each item. <br />
[Use case](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-1)

F4) Regular users must be able to set an owner for each item by entering the first name, last name and the phone number of the owner to the corresponding items. <br />
[Use case](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-1)

F5) Regular users must be able to enter an email address where the information about the purchase will be sent. 
* The email address is entered twice for verification.
* Purchase information sent to the item buyer via email must contain the names of the item owners, their items (serial numbers and prices) and the total sum of the donation.<br />
[Use case](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-1)

F6) Regular users must be able to view the item counter and the donation counter on the main page of the web store.
* The item counter must show the number of items, which have been purchased so far. 
* The donation counter must show the amount of money that has been donated so far by purchasing the items.

F11) Regular users must be able to confirm that they have read the terms and conditions of the Duck Race and agree to it.
* They must do this before they purchase a duck.
* If they do not confirm this, the purchase cannot be made.
* The terms and conditions must be visible to the user.<br />
[Use case](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-1)

### _Administrating user_

F7) Administrating user must be able to log in.
* After logging in, they will see a page called “Administraatori valikud” which users who have not logged in cannot see.
* Note that user management is covered by a different project.

F8) Administrating user must be able to search an item’s information on the admin page.
* Item information contains the item owner’s first name, last name and phone number and the item buyer’s national identification code and email.
* Administrating user must be able to find this, given they have an item (a serial number). <br />
[Use case](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-2)

F9) Administrating user must see statistics about sales.
* Charts about how many items have been sold in n days, weeks, months where n = 1,2,3…31
* Charts about how much has been donated in n days, weeks, months where n = 1,2,3…31 <br />
[Use case](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-5)

F10) Administrating user must be able to add sold items to the database.
* Some items will be sold at the Duck Race just before it begins. Administrating users must be able to add these purchases to the database manually.<br />
[Use case](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-4)

F12) Administrating user must be able to export the statistics.
* The following formats must be supported: .csv.
* The statistics mean the info described in the requirement F9.<br />
[Use case](https://github.com/pardiralli-dev/pardiralli/wiki/Use-cases#use-case-3)

F13) Administrating user must be able to open and close the possibility to purchase items.


### _General_

F10) After the item purchase transaction, the Pardiralli web application must receive the buyer's national identification code from the bank.

### _Nice to have_

F11) Purchase confirmation is sent to the buyer by a SMS. This will make sure that the user receives and sees the information about their purchase.


## Non-functional requirements

NF1) Pardiralli web store must be able to service 5000 buyers a day.

NF2) First time administrating user must be able to find the information about the owner and buyer of an item in less than 5 minutes given that the admin knows the item (a.k.a. the serial number) and he/she is on the admin page.

NF3) An administrative query shall take no longer than one second to complete on 500 kb/s bandwidth.

NF4) After a successful purchase of the item(s) from Pardiralli web store a notification of the transaction must be sent after no more than 5 minutes after the purchase.

NF6) The web store shall support the following browsers: MS Edge 13, Firefox 45, Chrome 50, Internet Explorer 9. 

NF7) In case of unsupported POST and GET requests the web store must return HTTP status code 404.

NF8) It should take less than a minute for first-time users to enter the required information to buy one item and click on the bank link.

NF9) CSS files written by developers shall have no more than 5 CSS errors measured by the W3C CSS Validation Service. 

NF10) The web store is well-documented:

* Code is sufficiently commented.

    * All public server-side methods must be documented.

* Within the web store there exists a user guide that is visible to users.

    * The user guide briefly explains the process of purchasing items. 

* Project vision, overview, functional and non-functional requirements are documented.

## Mock-up

The initial mock-up can be found here: [mock-up](https://app.moqups.com/tuules69/IcawtkLkJG/view).

Note that the mock-up consists of three pages which can be switched with the arrows in the upper right corner of the page. Do note also that there is one page not present due to the fact that its design is most likely trivial: namely, after a regular user who wishes to purchase items has inserted all the necessary information and pressed the "Osta" button, they are directed to a page where they see a summary of their purchase, the sum they need to pay and the bank links from which they have to choose.
