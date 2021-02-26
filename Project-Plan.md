# **Welcome to the projectteam12 wiki!**

### Table of Contents
 1. [Project Summary](https://github.com/rishabhpar/porjectteam12/wiki/Project-Plan#summary)
 2. [Sketch](https://github.com/rishabhpar/porjectteam12/wiki/Project-Plan#sketch)
 3. [Tools and Approaches](https://github.com/rishabhpar/porjectteam12/wiki/Project-Plan#tools-and-approaches)
 4. [Feature Summaries](https://github.com/rishabhpar/porjectteam12/wiki/Project-Plan#feature-summaries)
 5. [GitHub Usage](https://github.com/rishabhpar/porjectteam12/wiki/Project-Plan#github-use)
 6. [Conventions](https://github.com/rishabhpar/porjectteam12/wiki/Project-Plan#conventions)

## Summary

**The goal of our project is to develop a web application for a Hardware-as-a-Service (HaaS) provider. The user of the website seeks to borrow/return one of two hardware resources the provider offers. They can use these resources within their own projects they have created within the site.**

A user will log into the web application if they have an account, or they will create an account if they do not have one. In order to login, we will ensure security by sending a verification code via email. Login information will be encrypted and stored in a database to prevent duplicate accounts and ensure security.

Once logged in, the user will see the projects associated with the account or have the ability to create a new project. If the user selects an existing project to work in, they can click on their project of choice and navigate to the project interface. To create a project, the user will need to provide a name and description of the project. Once it is created, they can enter the project interface for the newly created project.

In the project interface, the user will be able to view the HaaS provider’s stock of their two hardware sets. With this information, the user can submit a request to checkout available hardware sets or return borrowed hardware sets. Since the HaaS provider has a limited amount of hardware sets, the information about borrowed/available hardware will be stored in a database which serves log to ensure the provider does not have a shortage.

Another feature of the project interface is the ability to view datasets that can be helpful for the project. For example, if the first hardware set the HaaS provider has is a GPU, then a usage for the hardware would be for machine learning. Machine learning requires data, and having a feature which provides dataset recommendations would be helpful.

## Sketch
Access sketch [here](https://github.com/rishabhpar/porjectteam12/blob/main/EE-461L-design.pdf)
## Tools and Approaches
The frontend will be developed using React.js with help from HTML5 and CSS3 for styling. The backend will be created with Python in the [Flask](https://pypi.org/project/Flask/) framework, especially to access and use database information via API. The database itself will be done with [MongoDB](https://pypi.org/project/mongoengine/) via [pymongo](https://pypi.org/project/pymongo/) to leverage the document-oriented program. The website backend itself will be hosted in Google Cloud and the application on Heroku so the website can be accessed by the public.

In order to do 2-factor authentication, we will send a random verification email to the user who is logging in using the [Flask-Mail](https://pypi.org/project/Flask-Mail/) and [random2](https://pypi.org/project/random2/) Python packages. In order to encrypt sensitive data, we will use the [cryptography](https://pypi.org/project/cryptography/) Python package. In order to aid the development and test of our APIs, we will use [Postman](https://www.postman.com/). To access the PhysioNet databases, we will use the [wfdb](https://pypi.org/project/wfdb/) Python package. To allow users to download datasets as a zip, we will use the [download](https://pypi.org/project/download/) Python package. To allow users to preview the datasets, we will use the [preview-generator](https://pypi.org/project/preview-generator/) Python package.

## Feature Summaries

**A view of our progress can be found [here](https://github.com/rishabhpar/porjectteam12/milestones?direction=asc&sort=title&state=open).**

#### USER MANAGEMENT

[Feature 0)](https://github.com/rishabhpar/porjectteam12/projects/24) A landing page to serve as the front end for the users to view when they navigate to our web application.

[Feature 1)](https://github.com/rishabhpar/porjectteam12/projects/5) A sign-in area where users can sign in by providing their user id and password. If a user clicks on New User, display a pop-up that allows them to enter a new user id and password.
-   Implement the UI for a sign in page
-   Implement the UI for a sign up page    
-   Build an API with the following functions to communicate with the user login database
-   authenticateCredentials(String userId, String password)
-   createAccount(String userId, String password, String email)
	-   This will return a response that verifies if the username and email are unique and add the credentials to the database with a flag for email verification. Once the email is verified then the flag is updated to active.
-   verifyEmail()
	-   Verifies the email before creating the new account. This step is needed because when we login we do 2fa with email, so a valid and unique email is required. This function will be implemented as a button that is sent in an email to the email associated with the account.
    
[Feature 2)](https://github.com/rishabhpar/porjectteam12/projects/7) An area where users can create new projects, by providing project name, description, and projectID.
-   Create a form to create a new Project. Requires a name, description and a unique ID
-   After creating a new project the project will show up in the list of projects
-   Add a login per project (possibly)

[Feature 3)](https://github.com/rishabhpar/porjectteam12/projects/9) An area where users can choose to login to existing projects.
-   This will be a UI that has a list of existing projects and a search bar. You can sort the projects based on creation date, last edited date, name of the project, etc.
-   You can then select the project and login to the chosen project

[Feature 4)](https://github.com/rishabhpar/porjectteam12/projects/11) A database where you can save user information and project information.
-   The fields of the **User Information (DB1)** are userId (unique), email(unique), password, list of projectIDs the user is associated with. These are all encrypted. This will be in MongoDB. **Primary Key (userId)**
-   The fields for the **Project Information (DB2)**  are userId (unique), projectId (unique per userId), creation date, last edited date, list of HW1 IDs used by the project, list of HW2 IDs used by the project.  **Primary Key(userId, projectId)**
-   The reasons for not merging DB2 and DB3 (see Feature 9) is so that we have a method of seeing all HW items, even the ones that are not assigned to a project at the moment.

[Feature 5)](https://github.com/rishabhpar/porjectteam12/projects/13) An API to access information stored in the database.
- Create Data Access Objects that will allow us to interface with each database.
- These objects will have functions depending on the use cases of each database (reading, writing, updating, etc).
- **User Information (DB1)**
  - A Function to connect the Data Access Object to the DB
  - A Function that verifies login credentials. Make sure that account is verified.
  - A Function to store new account credentials / make sure information is unique (send response accordingly).
  - A Function to update the status of an account to verified ( Once email verification has been made).
  - A Function to send account verification email.
  - Extension - A Function for forgotten passwords. (Sends a link to update the password to the email address).
  - A Function for updating passwords (the information they type when updating will be sent into this backend function to make the database change)
- **Project Information (DB2)**
  - A Function to connect the Data Access Object to the DB
  - A Function to get the list of all project IDs
  - A Function to get details for a single project given a projectID
  - A Function to create a new Project
  - A Function to edit existing project Details (For example the last edited date will update every time a change is made to the project). ( Can take a JSON input to make the function more generic)
  - A Function for deleting a project.
- **Hardware Information (DB3)**
  - A Function to connect the Data Access Object to the DB
  - A Function to get the next HW<type> item that is not in use, but is working
  - A Function to update the status of a HW item (Takes in a JSON to be generic and work for various types of updates).
  - A Function to add a new HW item to database
  - A Function to delete a HW item from the database



[Feature 6)](https://github.com/rishabhpar/porjectteam12/projects/15) Security features to encrypt the userid and password.
-   Encrypt and decrypt the userIds, passwords, and emails such that our software never sees any of the unencrypted personal information except exactly during the steps for verifying login.
-   Encrypt the userId and password with a <insert technique> method of encryption    
-   Encrypt user credentials immediately before sending messages to backend/database    
-   This meets Stakeholder Nodel n and System Requirements m

#### RESOURCE MANAGEMENT

[Feature 7)](https://github.com/rishabhpar/porjectteam12/projects/16) A display area which shows the capacity of HWSet1 and HWSet2.
-   UI for progress bar to show resources capacity.
-   Hovering over it will display this information in detail with numbers.


[Feature 8)](https://github.com/rishabhpar/porjectteam12/projects/17) A display area which shows the availability of HWSet1 and HWSet2.
-   Progress bar to display availability of each HW set, total occupied, personal occupied, available.
-   Hover over effect to demonstrate detailed amounts.


[Feature 9)](https://github.com/rishabhpar/porjectteam12/projects/19) A database where the HW information can be stored and can be retrieved from.
-   HW Information will be stored in its own MongoDB database (NoSQL - document database).
-   The fields for the **HW Information (DB3)** is a HW Id (in combo with HW type is the unique key) , HW type (HW1 or HW2 ..), a status (in use, not in use), working status (working, not working). **Primary Key (HW Id, HW type)**
   
[Feature 10)](https://github.com/rishabhpar/porjectteam12/projects/18) A display area which shows how many units of HWSet1 and HWSet2 user wants to checkout and later checking.
-   Entry box to fill out how much memory the user wishes to check in/check out.
-   Toggle button to decide whether checking in memory or checking out memory.

 
#### DATA ACCESS

[Feature 11)](https://github.com/rishabhpar/porjectteam12/projects/12) A display area (text) which shows a bulleted list of datasets available on the public dataset. Please note that physionet.org is provided as a suggested dataset. You can either use this dataset and/or recommend other datasets.
-   We will have a new page that displays all the datasets and the user will be taken there after adding a new dataset.
    
[Feature 12)](https://github.com/rishabhpar/porjectteam12/projects/14) An option to download one of the datasets as a zip file.
-   We will put buttons next to the dataset names/links which will allow you to download as a zip file.

#### DEPLOYMENT  

[Feature 13)](https://github.com/rishabhpar/porjectteam12/projects/21) Cloud
-   We will use Google Cloud to deploy our backend and Heroku to host the webpage.
-   We will use MongoDB Atlas (MongoDB’s cloud database service) to host our database in the cloud as well. It works with GCP so it will work well with our stack.

[Feature 14)](https://github.com/rishabhpar/porjectteam12/projects/22) Testing
-   To ensure the product is reliable, we will test the core functions of the program as we develop. As we develop we will make sure to do thorough inspections when review pull requests. We will:
    -   Test the functionality of the login screen as we develop
    -   Test the communication between login screen and the database
    -   Test the functionality of new project screen 
    -   Test the communication between new project screen and the database
    -   Test the communication between existing project search/display and the database
    -   Test the functionality of the individual project screen to make sure the proper information is displayed regarding the hardware sets from the database
    -   Test the communication between the ‘Find Datasets’ button in a project site and the PhysioNet database hosting site
    -   Test our APIs with the service Postman
    -   Retest all of the above after we deploy the product on the cloud

[Feature 15)](https://github.com/rishabhpar/porjectteam12/projects/23) Scalable
-   To make our product scalable we can use the cloud. This will let us add more servers as needed if our website gains more traction
-   We planned ahead on the database design to scale for additional HW types that users can checkout
-   We can research load balancers and the use of caches to increase scalability, although this would be if time permits. If there is enough time, we can implement caches first to improve request retrieval speed.

## GitHub Use

We plan on using the GitHub project tab in the repository to document our ideas for features and corresponding user stories. Each [project](https://github.com/rishabhpar/porjectteam12/projects?query=is%3Aopen+sort%3Aname-asc) is actually a feature we will be using to meet system requirements and tackling stakeholder needs. Within each feature project we will have a Kanban board with three columns: Todo, In-progress, and Done. Each column will have cards which will house the user stories. A user story will be detailed with links to corresponding to Issues. Issues, a feature of GitHub, allows us to create short reminders about what work-items use developers need to work on. These Issues will be either a coding related work-item or a research related work-item. Essentially, Issues are a great way to keep track of tasks, enhancements, and bugs for your projects. They also allow us to assign work-items to members in our team.

## Conventions

 - We will tabulate by using 4 spaces by encoding a tab input in the IDE to place 4 spaces.
 - Class names - start with a capital letter and then camel-case afterwards.
 - Method names - lower case and use underscores for readability.
 - Variables - start with lower case and then do camel-case afterwards.
 - Special structures, for instance: if/else, for, foreach, while and so on, should follow next rules:
	-   There should be a space between the name of the structure and the following parentheses (for better readability)
	-   Conditions should be separated with space (for better readability)
	-   There is no space after the left bracket and before the right bracket
	-   Inner conditions (cases or other code) should be indented with the tab