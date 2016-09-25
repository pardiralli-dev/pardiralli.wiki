# Definitions

Please see our [glossary](https://github.com/pardiralli-dev/pardiralli/wiki/Glossary).


# Use case 1

**Name:** Buying items

**Description:** A user buys x number of items with a price of y euros per item for an arbitrary number of owners. The price and the number of items may differ among the owners.

**Primary actor:** Regular user (user).

**Preconditions:**
* The service is available and all systems (Pardiralli web store and its database) are operating normally. 
* The user is on the main page of the web store.

**Mockup:** [web store mockup](https://app.moqups.com/tuules69/IcawtkLkJG/view/page/ad64222d5)

**Basic flow:**
* **1.** The user enters the personal information of an owner-to-be (OTB, the person for whom the item buyer wants to buy the item).
    * The user enters the OTB’s first name to the “Eesnimi” text area.
    * The user enters the OTB’s last name to the “Perekonnanimi” text area.
    * The user enters the OTB’s phone number to the “Telefoninumber” text area.
* **2.** The user enters the purchase information of the items to be purchased for the OTB.
    * The user enters the number of items that will be purchased for the OTB in the “Partide kogus” text area, which has a default value of 1.
        * Alternative: The user clicks on the increase button (marked with “+”) next to the text area to increase the number of ducks by one.
            * User repeats the previous step (the user can repeat it up to the number of items in stock).
        * Alternative: The user clicks on the the decrease button (marked with “-”) to decrease the number of ducks by one.
            * If the number in the text area is 1, then clicking on the decrease button will not decrease the number of ducks. 
    * The user clicks on the increase button (marked with “+”) next to the “Ühe pardi hind” text area, which has a default value of 5, to increase the price per duck.
        * The price (€) increases as follows (by clicking on the increase button): 5 -> 10 -> 25 -> 50 -> 100.
        * User repeats the previous step (if the price is 100 euros, the price will not increase by pressing the increase button).
        * Alternative: The user clicks on the decrease button (marked with “-”) next to the “Ühe pardi hind” text area to decrease the price for each duck.
            * The price (€) decreases as follows (by clicking on the decrease button): 100 -> 50 -> 25 -> 10 -> 5.
            * If the number in the text area is 5, then clicking on the decrease button will not decrease the price.
* **3.** The donation sum for that OTB is shown after the label “Summa: ”. The total donation sum made by the user is shown after the label “Summa kokku: ”.
* **4.** Possibility: The user presses the “+ Lisa inimene” button to add another OTB. The user repeats steps number 1 and 2.
* **5.** The user enters their email to the “E-mail” text area and “Kinnita e-maili” text area.
    * If the entered e-mails are not the same, the message “E-mailid ei kattu! Sisestage uuesti.” appears and the user repeats step 4.1.
* **6.**  The user presses the “Osta” button and is directed to the page where they can choose between bank links (Swedbank, LHV, Nordea and SEB bank links).
* **7.**  The user clicks on a bank link and proceeds with actions required by the bank to make the donation. 
    * Alternative: The user presses the “Tagasi” button to return to the web store’s main page to edit any previously entered information.
* **8.**  The donation is a success and a confirmation e-mail is sent to the user’s e-mail. The confirmation e-mail contains the purchase information: the names of the item owners, their items (serial numbers and prices) and the total sum of the donation.
    * Alternative: Bank returns a negative answer and user is notified of the failure.

**Functional requirements covered:**

* [F1, F2, F3, F4, F5](https://github.com/pardiralli-dev/pardiralli/wiki/Requirements#functional-requirements)

# Use case 2

**Name:** Finding information about a sold item, given the item’s serial number

**Description:** After the Pardiralli event the organizer needs to find out the item X owner's first name, last name, phone number and buyer’s email given the item’s serial number.

**Primary actor:** Administrator (admin).

**Mockup:** [query mockup](https://app.moqups.com/tuules69/IcawtkLkJG/view/page/aab583612)

**Preconditions:**
* Pardiralli web store and database are operating normally.
* The admin has loggen in and is located at the admin page.
* Item with the given serial number has been sold before the event.

**Basic flow:**
* **1.** Admin clicks on “Otsing”.
* **2.** Admin clicks on the search bar (“Otsi pardinumbrit”) and writes the item’s serial number.
* **3.** Admin clicks on “Otsi”.
    * Alternative: 500 ms after admin has finished typing the item’s serial ID an AJAX request will be sent to server given that JavaScript is activated in the admin’s browser.
    * Alternative: admin presses key “enter”.
* **4.** Table with owner’s first name, last name, phone number and buyer’s email address will appear in one row.
    * Alternative: empty table appears if no item with the given serial number has been sold.

**Functional requirements covered:**
* [F8](https://github.com/pardiralli-dev/pardiralli/wiki/Requirements#administrating-user)


# Use case 3

**Name:** Finding the total number of sold items in the last two days

**Description:**  Admin needs to find out how many items have been sold in the last two days.

**Primary actor:** Administrator (admin).

**Mockup:** [statistics mockup](https://app.moqups.com/tuules69/IcawtkLkJG/view/page/a962c3528)

**Preconditions:**
* Pardiralli web store and database are operating normally.
* The admin has loggen in and is located at the admin page.

**Basic flow:**
* **1.** Admin selects “Päev” under chart “Müüdud parte”
* **2.** Admin selects “2” from “Vali ajavahemik” under the chart“ Müüdud parte” 

**Functional requirements covered:**
* [F9](https://github.com/pardiralli-dev/pardiralli/wiki/Requirements#administrating-user)




