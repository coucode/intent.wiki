# User Stories

## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form. 
  * When I'm on the signup form: 
    * I would like to be able to enter my first name, last name, email address, password, repeat password, and optional link to a profile picture on a clearly laid out form. 
    * I would like the website to log me in upon successful completion of the sign-up form. 
  * When I enter invalid credentials on the sign-up form: 
    * I would like the website to inform me of the validations that I failed to pass, while keeping the form fields filled out.
 
### Log In
* As a registered and authorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the login form: 
    * I would like to be able to enter my email and password on a clearly laid out form. 
    * I would like the website to log me in upon successful completion of the log-in form.
  * When I enter invalid data on the log-in form: 
    * I would like the website to inform me of the validations I failed to pass, while keeping the form fields filled out.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the sign up and log in forms to allow me to visit the site. 
  * When I'm on either the sign up and log in forms: 
    * I can click on a Demo User button to log me in and allow me access as a normal user and grants me access to test the site's features and functionality without needing to stop and enter credentials. 

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar. 
  * While on any page of the site: 
    * I can log out of my account and be redirected to the Splash Page...allowing me to keep my information secure.

## Categories
### Create a Category
* As a registered and authorized user, I want to be able to create a category of topics. 
  * When I'm on the category form: 
    * I would like to enter my category name, headline, description, select an icon, and indicate if the category is private.
  * When I enter invalid data on the new category form: 
    * I would like the website to inform me of the validations I failed to pass so that I may rectify the error(s).

### Read a Category
* As a registered and authorized user, I want to be able to view the categories that I have access to. 
  * While on any page of the site:
    * I can click on the left navigation bar and see the categories that are available to me. 
  * When I click on a category: 
    * I can view information about the category as well as all of the topics that are associated with the category.

### Update a Category
* As a registered and authorized user, I want to be able to update an existing category.
  * When I'm on the `/category/:id` page: 
    * I would like to be given the option to open a form that allows me to edit the category name, headline, description, purpose, icon, and privacy.
  * When I enter invalid data on the update category form: 
    * I would like the website to inform me of the validations I failed to pass so that I may rectify the error(s).

### Delete a Category
* As a registered and authorized user, I want to be able to delete an existing category, along with all of the topics and steps inside of that category. 
  * When I'm on the `/category/:id` page:
    * I can click a delete button to delete the category. 
    * The associated topics and steps will be deleted. 
    * I should only be able to delete a category that I am the owner of. 

## Topics
### Create a Topic
* As a registered and authorized user, I want to be able to create a topic. 
  * When I'm on the /category/:categoryId/topics/ page, I can click a button that opens a form to make a new topic:
    * I would like to enter my topic name.
  * When I enter invalid data on the new topic form: 
    * I would like the website to inform me of the validations I failed to pass so that I may rectify the error(s).

### Read a Topic
* As a registered and authorized user, I want to be able to view all of the topics within a category. 
  * When I click on a category: 
    * I can view all of the topics that are associated with the category.

### Update a Topic
* As a registered and authorized user, I want to be able to update an existing topic.
  * When I'm on the /category/:categoryId/topics or /category/:categoryId/topics/:topicId page:
    * I would like to be given the option to open a form that allows me to edit the topic name or category.
  * When I enter invalid data on the update topic form: 
    * I would like the website to inform me of the validations I failed to pass so that I may rectify the error(s).

### Delete a Topic
* As a registered and authorized user, I want to be able to delete an existing topic, along with all of the steps inside of that category. 
  * When I'm on the `/topics/:id` page:
    * I can click a delete button and it will open a modal prompting me to confirm my choice. 
    * The associated topic and steps will be deleted. 
    * I should only be able to delete a topic that I am the owner of.
  
## Steps
### Create Steps
* As a registered and authorized user, I want to be able to create a step. 
  * When I'm on the `/topics/:id/steps/edit` page: 
    * I would like to enter the following required fields: step number, summary, description.
  * When I enter invalid data on the new steps form: 
    * I would like the website to inform me of the validations I failed to pass so that I may rectify the error(s).

### Read Steps
* As a registered and authorized user, I want to be able to view all of the steps for a topic. 
  * When I click on a topic: 
    * I can view the steps.

### Update a card
* As a registered and authorized user, I want to be able to update existing steps.
  * When I'm on the `/topics/:id/steps/edit` page: 
    * I would like to be given the option to open a form that allows me to edit the step numbers, summary, descriptions.
  * When I enter invalid data on the update steps form: 
    * I would like the website to inform me of the validations I failed to pass so that I may rectify the error(s).

### Delete a card
* As a registered and authorized user, I want to be able to delete an existing step.
  * When I'm on the `/topics/:id/steps/edit` page:
    * I can click a delete button and it will open a modal prompting me to confirm my choice. 
    * The associated knowledge cards will be deleted. 
    * I should only be able to delete a card that I am the owner or verifier of.
