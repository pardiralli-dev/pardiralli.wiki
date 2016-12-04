# Manual testing

## Regular user

As we are poor students with no money whatsoever, we decided to hardcode the payment sum to always be 0.01 euros to test the buying process. To manually verify the regular user functional requirements, we conducted a mock payment of 20 euros  with one of the two owners being Ronald Bilius Weasley and the other Quirinus Quirrell. For Ronald, two ducks with a price of 5 euros were bought and for Quirrell one duck with a price of 10 euros was bought. 

The screenshots for the buying process can be found [here](http://kodu.ut.ee/~ppaluoja/pardiralli/).

As seen from the previous images, functional requirements F1, F3, F4, partially F5 and F11 are covered: a user was able to buy several items for owners, whose first name, last name and phone number were set to the corresponding items. There was a "Nõustun kasutustingimustega" box for the user to confirm that they have read the terms and conditions of Pardiralli and agree to it. The Swedbank bank link was used to conduct the payment. 

## Administrating user

All of the functional requirements are specified here: [link](https://github.com/pardiralli-dev/pardiralli/wiki/Requirements#administrating-user). Below, each requirement is brought out in its own subsection and specific points of the requirements are in italics.

### F7

_Administrating user must be able to log in._

As can be seen from the following two images, the administrating user is, indeed, able to log in. The log in button is highlighted with red.

![Image 1](https://i.imgsafe.org/438ea84e65.png)
![Image 2](https://i.imgsafe.org/438e53ece6.png)

_After logging in, they will see a page called “Administraatori valikud” which users who have not logged in cannot see._

Currently, the administrating user instead sees the main page. However, they see the choices in the menu marked with red on the following image. If on ehas not logged in, they will still see the menu; however, upon clicking on one of the menu tiems, they will be prompted to log in (see image above).

![Image 3](https://i.imgsafe.org/43a81eca03.png)

### F8 

_Administrating user must be able to search an item’s information on the admin page. Item information contains the item owner’s first name, last name and phone number and the item buyer’s  email. Administrating user must be able to find this, given they have an item (a serial number)._

As we can see from the image below, the administrating user is indeed able to seach for an item's information. Upon inserting the serial number "1", the following info is provided: item owner’s first name, last name and phone number and item buyer's email.

![Image 4](https://i.imgsafe.org/43eb61ecb6.png)

### F9

_Administrating user must see statistics about sales: charts about how many items have been sold in n days, weeks, months where n = 1,2,3…31; charts about how much has been donated in n days, weeks, months where n = 1,2,3…31._

Looking at the image below we can see that on the statistics page there are graphs holding that precise information. The user is able to choose the start and end date for these statistics; for example, after choosing the start date November 1st 2016 and end date December 4th 2016, the following graph is generated:

![Image 5](https://i.imgsafe.org/43ec9c7445.png)

### F10

_Administrating user must be able to add sold items to the database. (Due to the fact that some items will be sold at the Duck Race just before it begins. Administrating users must be able to add these purchases to the database manually.)_

This the administrating user is able to do at the insertion page. After inserting the information visible below

![Image 6](https://i.imgsafe.org/4423a0887b.png)

and then going to the search page and searching for said item, the search is successful:

![Image 7](https://i.imgsafe.org/44321d07d3.png)

### F12

_Administrating user must be able to export the statistics. The following formats must be supported: .csv. The statistics mean the info described in the requirement [F9](https://github.com/pardiralli-dev/pardiralli/wiki/Requirements#functional-requirements)._

The admin is able to export the statistics at the statistics page, as can be seen from the following image:

![Image 8](https://i.imgsafe.org/443f6ae343.png)

After choosing the beginning date December 1st and end date December 4th, a csv file is automatically downloaded:

![Image 9](https://i.imgsafe.org/444cba0487.png)

When opening the csv file, the following contents can be seen:

![Image 10](https://i.imgsafe.org/44922c94b5.png)

### F13

_Administrating user must be able to open and close the possibility to purchase items._

Even though this worked for some time, due to the changes to the front page we had no time to make this work.