We conducted a peer review on the ConsultationWeb ([GitHub link](https://github.com/JaanJanno/ConsultationWeb)) application.

**Date and time of reviewing**: 18.11.2016, 16:15

**Overview**: We firstly cloned the repository and looked at the code. We then did some black-box testing at Heroku and, finally, we looked how the requirements for the application were covered. Note that our recommendations are located within each bullet point, if it was necessary to specify it. In general, we think that the application is very well built and designed (both the code and visual outlook). However, since the aim of this review is to bring out problematic bits of the application, we did not specifically mention the well-developed aspects of the application. The most important issues that we recommend be fixed immediately, are related to security and can be found in the section Security Issues.


# Code review
## Design issues
* Although in general, the MVC project structure is neatly followed, one anomaly can be found: the duplication of folders called domain and repository. There are two of those each; one set of those can be found within the ee.avok.consultation folder and the other one within ee.avok.consultation.auth folder.
* Heroku environmental variables should not be located within a separate file (HerokuConfiguration) as they currently are, but should instead be defined within the application.properties file


## Antipatterns
* There are antipatterns, due to which in some of the controllers (e.g. the method SubmitStudentFeedBackForm in the FeedbackController.java file) authentication is checked remotely - this allows people who are not actually authenticated to get unauthorized access.


## Useless or ineffeicient code

* Useless code: the CSS file style.css contains definitions of a wide range of colours which appear to never be used anywhere in the project.
* The 6500 lines of CSS code in the style.css file might be difficult and pointless to handle and maintain. Furthermore, if this style is only meant for the “Mimin admin page” (as specified in the comment at the beginning of the CSS file - even though we could not find a file with such a name from your repository), it should not be named as style.css, which indicates a wider sphere of influence. 
* Inline scripts are used - this is bad practice.


## Security problems
* The password in the Account.java file is held as a plain String with no security. We recommend using at the very least the @Password annotation of Java Spring.
* Another big problem is manual session handling. It should never be necessary - Spring has built-in methods to handle sessions. Building session handling manually means that security flaws may easily be introduced. Currently random Strings are generated for session keys, which could easily be done with Spring’s own methods, which have been tested and are known to work securely. 
* Local passwords and usernames are held as plain Strings in the application-postgres.properties and application-tests.properties files. While this is not much of a security risk as these are local variables, hardcoding database’s credentials within configuration files in not good coding style.
* There are some comments present at HTML files - this can be useful information to an attacker. For example, they can see that Thymeleaf is used.


## Other issues
* The code is barely commented - this can become an issue with maintenance.
* Without knowing any of the actual usernames and passwords, we were able to log into the system with our first guess (username: admin and password: admin). While we realize this is O.K. during the building process, since the application is technically live right now, too, this username-password pair should be changed or deleted.
* Estonian and English are used interchangeably within the application. The application should be fully in one language or the other. Being “primarily” in one language - as specified in the non-functional requirement no. 1 - is not good style. We recommend settling in on one language: the application should probably be in Estonian and the code might be in English, for example.
* HTML files contain inline style elements, which is bad practice.
* There are HTML validation problems: one page has a table which has a form element as its child. Forms are not allowed to be inside of a table. We recommend the team to run their application through HTML and CSS validators to eliminate this and other similar problems.
* Javascript files are linked at the ends of HTML files, even though they should be linked in the head tag.

# Installation testing
* Getting the application to work within our own computers was very easy. We tried two things:
    * We firstly cloned the repository into Intellij (since it worked very well in Intellij, we see no reason to recommend only Eclipse in the installation instructions) and did not build/create a local postgres database. Even without the database, the application worked nicely and could be accessed as localhost.
* After that, we also tried to follow the installation manual.
    * Firstly, we installed Maven.
    * Then, we only needed to run the following command on command line: mvn spring-boot: run and then, everything also worked just fine.
    * We would like to comment that point 2 of the installation manual is a bit confusing.
        * The file that is referenced within it, already had the following configuration of profiles: _spring.profiles.active=test_
        * The instructions say to write ‘’postgres”, but it is unclear where exactly that should go.
* We ran all of the tests - they all passed. Great job, guys! (Then again, we did not look the tests over too closely - maybe they were just really simple tests or they omitted some things?).


# Acceptance testing

Note: we conducted acceptance tests in Heroku whereas the previous overview was done based on the repository’s master branch locally and without a database.

## Problems regarding functional requirements
* Functional requirement no. 1.6 is not covered.
    * On the request page, some form fields show help text on hover, but some do not (the following fields do not: degree, department, language). There isn’t an actual tooltip either, help text is only displayed on hover. Furthermore, some fields display two distinct help texts on hover: one styled with a black background displaying one type of info, other with the usual format which appears when a cursor hovers over an element. Multiple help texts such as these are not in taste.
* Requirement 2.2 is not covered either: we successfully uploaded a 6 GB file.
* Requirement 31 is not covered: when adding a new account at the accounts/manage page, it breaks. We tried to insert new account with the email test@test.com - after inserting the e-mail, a generic whitelabel error page with the message  “Post not supported” appears.
* We did not receive an email about the meeting time and place after admin had set it (requirement no. 4).
* Exporting statistics to a CSV file does not work as specified in requirement 21.


## Bugs not related to a specific requirement
* The authentication system does not fully work yet: when one logs in and creates a new request, then, after submitting it, they are logged out of the system automatically, as though they never had logged in. After pressing Submit, we recommend conducting a test to see whether the current user of the session is logged in or not.
* After trying to insert consultant feedback  at the page _/requests/2/consultantfeedback_, a popup was displayed that thanked us for our report, but then a whitelabel error message apeared displaying error 500:
_(type=Internal Server Error, status=500). could not execute statement; SQL [n/a]; nested exception is org.hibernate.exception.DataException: could not execute statement_
* An administrator can set a meeting in the past (on the page /setmeetings)
* There is a visual design issue - note the form field labels overlapping with the fields themselves: ![Image link](https://s13.postimg.org/np5v6kox3/webconsult.png)
* When trying to click on My Profile or My Calendar (from the menu that appears after logging in and hovering your mouse on the admin’s profile picture on the upper right corner), nothing happens.
* When trying to log in with an incorrect username and password, the system does not display a error message.
* Error handling concerning illegal URLs is missing: when trying to display a subpage, which does not exist, a generic whitelabel error message is displayed. A custom error.html file should be made.
* Screen sizes do not work: elements of the webpage often do not relocate logically and stop following their proper order.
* When turning off Javascript, the clock on the administrating user’s page does not work. In addition, when refreshing the page, the clock can be seen displaying the time 21:00 for half a second.
* Empty materials can be inserted on the materials page.
