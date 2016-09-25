### Source Code
The system will be a web application. More specifically, we will use HTML, Javascript and CSS for front-end, Spring for back-end and PostgreSQL for the database. We will use Heroku for initial live testing. 
The project will be open-source.

### Communications
We communicate with the client mainly via Skype and e-mail; when necessary, we will also use the phone. As the client is based in Tallinn and the development team in Tartu, face-to-face meetings will not become regular.
We communicate amongst ourselves by Skype and face-to-face meetings every Monday at 10AM-12PM and Thursday at 2PM-4PM.
We meet with our mentor every Thursday at 9:25 AM.

### Project roles
**Priit** is our (project) leader. He will make sure we get everything done by deadlines; he will also be responsible for updating the milestones and issues in the issue tracker.

**Tuule** is the communications manager: she will whisper with the wind, talk with ghosts even. But more mundanely, she will be responsible for communicating with our client, mentor and anyone else who needs communicating with.

**Mari** is responsible for all things written down: she will make sure all documentation is on point and can be found within the project wiki.

**Kaspar** will take on the role of a quality assurance person - he will closely scrutinize every line of code and make sure it’s up to standards.

Note that we have not assigned roles such as front-end, back-end etc: this is because none of us has strong preferences and we will assign tasks on a case-by-case basis, taking into account who will be free to do the task, who wants to do it, who has previous experience with it etc.

### Work process

_How and using what materials the customer is going to understand what we are going to build:_ We will demo the work we have done for a given iteration to our client at least three days before an iteration deadline. We will change our work according to the feedback given before the deadline if possible; if not possible we will create corresponding issues for the next deadline.

_How do we determine that the customer is accepting your solution proposal:_
We will put together an initial proposal on ourselves; asking questions from the customer where necessary. We will present the proposal to them. They will tell us what needs to be changed and we will implement the changes within the proposal. Once the client is satisfied, we will start implementing the proposal.

_We will decide when something is “done” when_
* The team members all need to agree that a task has been completed with sufficient quality;
* The client will be introduced to the solution and they will need to confirm it as being completed as well.

_How are we internally going to build the accepted solution:_
* Priit will be responsible for creating an issue in the issue tracker for a task.
* We will decide in unison who will be the assignee (the person who implements the task), unless there’s a volunteer.
* We will test the implementation according to the nature of the implementation.
* Kaspar will be responsible for making sure the code is good enough.
* Validation will be handled by Tuule and Mari 
* Verification will be handled by Kaspar and Priit

_When do we consider something ready to be published to the customer for review:_ We will demo our solution to the customer if every member of the development team is satisfied with the proposed solution and thinks it is presentable enough in order to show it to the client.

_How do we gather feedback from the customer and/or end users:_
We will gather feedback from the client during our meetings and communications thourgh Skype and e-mail. We will attend a meeting in October, in which there are more people than our immediate contact from the client’s side and present what we have done so far there.

As the system will be released after the end of the course “Software Project”, we cannot gather feedback from the end users.

### Scope

Note that the time estimations are approximate.

| Task description | Time Estimation | Assignee  |  iteration |
| ------------- |-------------|-----| -----|
|Set up Spring|10h|Kaspar, Priit|1|
|Creating the input fields for the user|14h|Tuule|2|
|Designing the UI for the user|11h|Tuule|2|
|Designing the UI for the administrator|15h|Tuule, Mari|2|
|Calculating statistics for the admin to see|6h|Mari|2|
|Creating database schema for web store|5h|Priit, Tuule|2|
|Creating database schema for administration management|5h|Priit, Tuule|2|
|Map Hibernate to database|7h|Priit, Tuule, Mari|2|
|Set up Heroku|2h|Mari, Tuule|2|
|Integrate GitHub with Heroku|5h|Mari, Tuule|2|
|Forward engineer database schema into database|1h|Tuule, Mari|2|
|Search system for the admin: they can find a certain purchase by some of the donator’s data, e.g. by item’s serial number|9h|Priit, Kaspar|2|
|Web store user input verification|4h|Priit|2|
|Implementing the Swedbank bank link|15h|Priit, Kaspar|3|
|Implementing the SEB bank link|15h|Kaspar, Priit|3|
|Implementing the LHV bank link|15h|Tuule, Mari|3|
|Implementing the Nordea bank link|15h|Tuule, Mari|3|
|Database roles and access|1h|Tuule|3|
|Web store exception handling|10h|Kaspar|3|
|Web store invalid input handling|3h|Priit|3|
|Setting up email confirmation|10h|Tuule, Mari|3|
|Web store tests|5h|Mari, Priit|4|
|Admin page tests|3h|Kaspar, Priit|4|
|Setting up SMS confirmation|20h|Priit, Kaspar|4|
|Integrating web store with Paadiralli home page|2h|Tuule, Mari|4|
|Setting up web store to live server|20h|Mari, Kaspar|4|
|Setting up live database|10h|Tuule|4|
|Database testing|10h|Tuule, Priit|4|
|Web store load tests|10h|Mari, Priit|4|
|HTML and CSS validation|1h|Priit|4|

