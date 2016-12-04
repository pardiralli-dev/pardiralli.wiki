We were reviewed by the Vacation Tracking application team. Their review can be found here: [link](https://github.com/leelokas/vacation_tracker/wiki/Peer-review).

Note: Comments made by the other team are in italic, our responsees are in normal text.

## Comments
* _If you write that you have a working CI, why/how is your heroku app out of date?_
* We have had a bit of a problem with tests throughout the semester; tests that rely on Selenium pass locally but sometimes not on CircleCI and we always did not notice that tests failed on CircleCI.
* _Navbar is not uniform (navbar on main page and navbar on search page are different for example)_
* Fixed.
* _Error messages (currently a block of red background and text) could look a lot better._
* We are also aware of this and we will make error messages more informative.
* _Log out button causes an error._
* Fixed.
* _The code style looks pretty good. Only improvement could be in the usage of comments - good code is self-explanatory. If you don't understand what the code does then you should extract some logic into another methods or use better variable names. For example IndexController.java index(Model model) method has too many unnecessary comments._
* Thanks. While we do see your point, we don’t fully agree. One should always err on the side of caution and rather comment more than less.


## Installation test.
* _No problems, getting the app up and running was very easy on a Linux machine._
* Cool.


## Acceptance test and Code review.

Note: Acceptance test is being run based on the 3rd iteration release notes


### Search page
* _From use case 2 point 3.1 doesn't seem to be implemented yet._
* Fixed.

### Insertion page
* _No message about the (un)successful insertion appears._
* It does now.
* _Ducks cannot cost anything other than integers (i.e a cost of a duck cannot be 1.5)._
* That is something we will look into as we have, indeed, not specified this with our client.
* _User can enter a phone number with letters in it._
* We will look into it.
* _If /search url is opened on 2 tabs then the search_async shares results in tabs. E.g. user pushes "Otsi!" in both tabs -> scrolls to the end in one tab -> cannot scroll to the end in the other tab because /search_async request thinks there are no more search results to show._
* Thank you for directing our attention to it.


### Statistics page
* _It is possible to enter an end date that is before the start date (not just error messages, but disabling dates in the calendar popup or something similar would be good)._
* Thanks again for directing our attention to it; this is fixed now.
* _"Kogutud raha" is different and wrong in every page. E.g. when there are 8 ducks bought and the total sum is 56€ then on Home page "Avaleht" the sum is 8€, on Statistics graph the sum is 0.42€ and on CSV file the sum is 1€_
* At the time of the review there was only demo main page up. Main page is supposed to display different numbers as the counters there will display all of the ducks bought and sold within the last race; whereas in the statistics page one chooses the timeframe for which one wishes to see the statistics.


### Main page
* _Literally nothing from 3rd iteration main page notes is seen. http://pardiralli.herokuapp.com/shows just a message 'Praegu on ostmine kinni, vabandame!' We assume it's because of the settings page functionality of opening and closing the webstore that's not working. Once html is manually changed the webstore becomes visible._
* When there currently is no race open, then nothing should be seen. One can display this content when going to the settings page and opening a new race.
* _User can enter a phone number with decimal points, e.g. 0.1234 is a "valid" number._
* Thank you, we will try to fix it, however it’s currently not a first priority.
* _Also the user is not able to navigate anywhere else in the app from the main page._
* Fixed.


### Bank links
* _Your task managing doesn't seem to be working for you guys. This issue for example: https://github.com/pardiralli-dev/pardiralli/issues/8. The issue was closed. And a lot of commits (21) have been done to the issue after that.
* A mistake was made indeed.
* _Definition of done: "The team members all need to agree that a task has been completed with sufficient quality" - if everyone all agreed it was done, why 2 more team members have added commits to it after closing the issue?_
* When defining what completing a task means, we did not mean closing an issue on GitHub, but rather a large portion of what we need to do in the application. E.g. we all will look over wether the main page does what it’s supposed to do an agree wether that is correct; we will not, however, go over every issue open on the issue tracker and see wether others have done the right thing. But, yes, committing to a closed issue was a fault in our ways.


### Settings page
* _The open and close buttons don't change the webstore that's supposed to be on the main page. The reason seems to be in IndexController - canBuyRightNow is true only if there exists a Race with no finish date. But the finish field of Race has @NotNull annotation and the admin cannot save a Race with no end date._
* Yes, this was due to updating our database but not our main page.
* _Currently a new race can only be added when there are no open races (but what if the user wants to plan ahead the new race while the current one is still ongoing?)_
* We have discussed this and come to the conclusion that this will never be the case: when the client wants to plan ahead for a race, they will set it it’s proper beginning date and not need to open it at the current moment.
