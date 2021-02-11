# **Welcome to the porjectteam12 wiki!**

### Table of Contents
 1. [Project Summary](https://github.com/rishabhpar/porjectteam12/wiki/Project-Plan#summary)
 2. [Sketch](https://github.com/rishabhpar/porjectteam12/wiki/Project-Plan#sketch)
 3. [Tools and Approaches](https://github.com/rishabhpar/porjectteam12/wiki/Project-Plan#tools-and-approaches)
 4. Feature Summaries
 5. GitHub Usage
 6. Conventions

## Summary

**The goal of our project is to develop a web application for a Hardware-as-a-Service (HaaS) provider. The user of the website seeks to borrow/return one of two hardware resources the provider offers. They can use these resources within their own projects they have created within the site.**

A user will log into the web application if they have an account, or they will create an account if they do not have one. In order to login, we will ensure security by sending a verification code via email. Login information will be encrypted and stored in a database to prevent duplicate accounts and ensure security.

Once logged in, the user will see the projects associated with the account or have the ability to create a new project. If the user selects an existing project to work in, they can click on their project of choice and navigate to the project interface. To create a project, the user will need to provide a name and description of the project. Once it is created, they can enter the project interface for the newly created project.

In the project interface, the user will be able to view the HaaS provider’s stock of their two hardware sets. With this information, the user can submit a request to checkout available hardware sets or return borrowed hardware sets. Since the HaaS provider has a limited amount of hardware sets, the information about borrowed/available hardware will be stored in a database which serves log to ensure the provider does not have a shortage.

Another feature of the project interface is the ability to view datasets that can be helpful for the project. For example, if the first hardware set the HaaS provider has is a GPU, then a usage for the hardware would be for machine learning. Machine learning requires data, and having a feature which provides dataset recommendations would be helpful.

## Sketch

MEHA AND TEJAL PLACE HERE

## Tools and Approaches
The frontend will be developed using React.js with help from HTML5 and CSS3 for styling. The backend will be created with Python in the Flask framework, especially to access and use database information via API. The database itself will be done with MongoDB to leverage the document-oriented program. The website itself will be hosted in Google Cloud so the website can be accessed by the public.

In order to do 2-factor authentication, we will send a random verification email to the user who is logging in using the [Flask-Mail](https://pypi.org/project/Flask-Mail/) and [random2](https://pypi.org/project/random2/) Python packages. In order to encrypt sensitive data, we will use the [cryptography](https://pypi.org/project/cryptography/) Python package. In order to aid the development and test of our APIs, we will use [Postman](https://www.postman.com/). To access the PhysioNet databases, we will use the [wfdb](https://pypi.org/project/wfdb/) Python package. To allow users to download datasets as a zip, we will use the [download](https://pypi.org/project/download/) Python package. To allow users to preview the datasets, we will use the [preview-generator](https://pypi.org/project/preview-generator/) Python package.