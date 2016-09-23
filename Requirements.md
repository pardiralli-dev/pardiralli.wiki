## Definitions
## Functional requirements
## Non-functional requirements

NF1) Pardiralli web store must be able to service 5000 buyers a day.

NF2) First time administrating user must be able to find the information about the owner and buyer of an item by the item’s serial number in less than 5 minutes given that the admin has the item’s serial number and he/she is on the admin page.

NF3) An administrative query shall take no longer than one second to complete on 500 kb/s bandwidth.

NF4) After a successful purchase of the item(s) from Pardiralli web store a notification of the transaction must be sent after no more than 5 minutes after the purchase. (Performance)

NF6) The web store shall support the following browsers: MS Edge 13, Firefox 45, Chrome 50. 

NF7) In case of unsupported POST and GET requests the web store must return HTTP status code 404. (Security)

NF8) It should take less than a minute for first-time users to enter the required information  to buy one item and click on the bank link.

NF9) CSS files written by developers shall have no more than 5 CSS errors measured by the W3C CSS Validation Service. 

NF10) The web store is well-documented:

* Code is sufficiently commented.

    * All public server-side methods must be documented.

* Within the web store there exists a user guide that is visible to users.

    * The user guide briefly explains the process of purchasing items. 

* Project vision, overview, functional and non-functional requirements are documented.
