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
    * The user enters the OTB’s first name to the "Eesnimi" ("First name") text area.
    * The user enters the OTB’s last name to the "Perekonnanimi" ("Last name") text area.
    * The user enters the OTB’s phone number to the "Telefoninumber" ("Phone number") text area.
* **2.** The user enters the purchase information of the items to be purchased for the OTB.
    * The user enters the number of items that will be purchased for the OTB in the "Partide kogus*" ("Amount of ducks") text area, which has a default value of 1.
        * Alternative: The user clicks on the increase button (marked with "+") next to the text area to increase the number of ducks by one.
            * User repeats the previous step (the user can repeat it up to the number of items in stock).
        * Alternative: The user clicks on the the decrease button (marked with "-") to decrease the number of ducks by one.
            * If the number in the text area is 1, then clicking on the decrease button will not decrease the number of ducks. 
    * The user clicks on the increase button (marked with "+") next to the "Ühe pardi hind" ("Price of one duck") text area, which has a default value of 5, to increase the price per duck.
        * The price (€) increases as follows (by clicking on the increase button): 5 -> 10 -> 25 -> 50 -> 100.
        * User repeats the previous step (if the price is 100 euros, the price will not increase by pressing the increase button).
        * Alternative: The user clicks on the decrease button (marked with "-") next to the "Ühe pardi hind" ("Price of one duck") text area to decrease the price for each duck.
            * The price (€) decreases as follows (by clicking on the decrease button): 100 -> 50 -> 25 -> 10 -> 5.
            * If the number in the text area is 5, then clicking on the decrease button will not decrease the price.
* **3.** The donation sum for that OTB is shown after the label "Summa: " ("Sum"). The total donation sum made by the user is shown after the label "Summa kokku: " ("Overall sum: ").
* **4.** Possibility: The user presses the "+ Osta part sõbrale" ("Buy ducks for your friend") button to add another OTB. The user repeats steps number 1 and 2.
* **5.** The user enters their email to the "E-mail" ("E-mail") text area and "Kinnita e-maili" ("Confirm your e-mail") text area.
    * If the entered e-mails are not the same, the message "E-mailid ei kattu! Sisestage uuesti." ("E-mails are not the same! Try again.") appears and the user repeats step 5 until the emails match.
* **6.** The user clicks on the word "tingimusi" in the checkbox label "Olen lugenud pardirallil osalemise tingimusi ja nõustun nendega." ("I have read and agree with the terms and conditions of participating in Pardiralli"). A new tab opens with the terms and conditions of participating in Parditralli. When the user has read them and agrees to them, they tick the checkbox.
    * Alternative: The user does not tick the checkbox. In this case, after they have pressed the "Osta" ("Buy") button, instead of being shown the bank links, they stay on the same page and are shown the message "Pardirallil osalemiseks tuleb nõustuda tarvilike tingimustega!" ("In order to participate in Pardiralli, you must read and agree with the terms and conditions!").
* **7.**  The user presses the "Osta" ("Buy") button and is directed to the page where they can choose between bank links (Swedbank, LHV, Nordea and SEB bank links).
* **8.**  The user clicks on a bank link and proceeds with actions required by the bank to make the donation. 
    * Alternative: The user presses the "Tagasi" ("Back") button to return to the web store’s main page to edit any previously entered information.
* **9.**  The donation is a success and a confirmation e-mail is sent to the user’s e-mail. The confirmation e-mail contains the purchase information: the names of the item owners, their items (serial numbers and prices) and the total sum of the donation.
    * Alternative: The bank returns a negative answer and the user is notified of the failure.

**Functional requirements covered:**

* [F1, F2, F3, F4, F5, F11](https://github.com/pardiralli-dev/pardiralli/wiki/Requirements#functional-requirements)

# Use case 2

**Name:** Finding information about a sold item, given the item’s serial number

**Description:** After the Pardiralli event the organizer needs to find out the item X owner's first name, last name, phone number and buyer’s email given the item’s serial number.

**Primary actor:** Administrator (admin).

**Mockup:** [query mockup](https://app.moqups.com/tuules69/IcawtkLkJG/view/page/aab583612)

**Preconditions:**
* Pardiralli web store and database are operating normally.
* The admin has logged in and is located at the admin page.
* Item with the given serial number has been sold before the event.

**Basic flow:**
* **1.** Admin clicks on "Otsing" ("Search").
* **2.** Admin clicks on the search bar ("Otsi pardinumbrit" ("Search for a duck")) and writes the item’s serial number.
* **3.** Admin clicks on "Otsi" ("Search").
    * Alternative: 500 ms after admin has finished typing the item’s serial ID an AJAX request will be sent to the server given that JavaScript is activated in the admin’s browser.
    * Alternative: admin presses the "enter" key.
* **4.** Table with owner’s first name, last name, phone number and buyer’s email address will appear in one row.

**Functional requirements covered:**
* [F8](https://github.com/pardiralli-dev/pardiralli/wiki/Requirements#administrating-user)


# Use case 3

**Name:** Downloading a text file with the total number of sold items in the last two days

**Description:**  Admin needs to find out how many items have been sold in the last two days and download this info in a text file.

**Primary actor:** Administrator (admin).

**Mockup:** [statistics mockup](https://app.moqups.com/tuules69/IcawtkLkJG/view/page/a962c3528)

**Preconditions:**
* Pardiralli web store and database are operating normally.
* The admin has logged in and is located at the admin page.

**Basic flow:**
* **1.** Admin clicks on "Ekspordi andmeid" ("Export data").
* **2.** A message appears in which the following choices can be made:
    * "Vali andmed, mida eksportida" ("Choose which data you want to export"). It is of the checkbox type with the following options (the user can choose multiple answers):
        * "Müüdud parte" ("Sold ducks")
        * "Kogutud raha" ("Money raised")
        * "Lehe külastatavus" ("Visitors in web page")
    * "Vali ajavahemik" ("Choose the time period"). It has two subquestions, both of which have clickable calendars:
        * "Alates" ("Beginning from"). The default option is a week before the current date.
        * "Kuni" ("Until"). The default option is the current date.
    * "Formaat" ("Format"). It has one option:
        * "Tavatekst" ("Plain text")
* **3.** Admin chooses suitable options and clicks "Ekspordi" ("Export").
* **4.** Admin is presented with a pop-up which allows them to choose, where on their computer they wish to save the file. Admin navigates to a folder, types a name for the file and clicks "Salvesta" ("Save").
* **5.** The file is downloaded.

**Functional requirements covered:**
* [F12](https://github.com/pardiralli-dev/pardiralli/wiki/Requirements#administrating-user)


# Use case 4

**Name:** Inserting sold items to database manually

**Description:**  Admin needs to be able to add items to database manually.

**Primary actor:** Administrator (admin).

**Mockup:** [inserting items mockup](https://app.moqups.com/tuules69/IcawtkLkJG/view/page/a64a7e361)

**Preconditions:**
* Pardiralli web store and database are operating normally.
* The admin has logged in and is located at the admin page.

**Basic flow:**
* **1.** Admin clicks on "Partide lisamine" ("Inserting ducks").
* **2.** Admin fills all the fields with the information they have. The fields are: "Eesnimi" ("First name"), "Perenimi" ("Last name"), "E-mail" ("E-mail"), "Telefoninumber" ("Phone number"), "Partide arv" ("No. of ducks"), "Ühe pardi hind" ("Price of one duck"). All of the fields are required.
* **3.** Admin clicks on "Lisa" ("Insert").
* **4.** A message appears on the screen with the status of the process. If the adding succeeded, the admin sees the message "Pardid edukalt lisatud" ("Insertion was successful"). If, for some reason, the info could not be added to the database, the message "Lisamine ei õnnestunud" ("Insertion did not succeed") appears.

**Functional requirements covered:**
* [F10](https://github.com/pardiralli-dev/pardiralli/wiki/Requirements#administrating-user)


# Use case 5

**Name:** Seeing the number of sold ducks

**Description:**  Admin needs to be able to see the number of ducks sold within the last two days.

**Primary actor:** Administrator (admin).

**Mockup:** [statistics mockup](https://app.moqups.com/tuules69/IcawtkLkJG/view/page/a962c3528)

**Preconditions:**
* Pardiralli web store and database are operating normally.
* The admin has logged in and is located at the admin page.

**Basic flow:**
* **1.** Admin chooses the date of ereyesterday in the field "Vali ajavahemiku algus" ("Choose the starting date").
* **2.** Admin chooses the current date in the field "Vali ajavahemiku lõpp" ("Choose the end date").
* **3.** After performing the click specified in point 2, the graph for the specified time period appears. The graph shows both the number of ducks sold overall by that date (including the date itself) and the number of ducks sold on individual days.

**Functional requirements covered:**
* [F9](https://github.com/pardiralli-dev/pardiralli/wiki/Requirements#administrating-user)


