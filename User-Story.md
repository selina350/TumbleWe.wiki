# Users

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

## Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

## Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.

## Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.


# Applications

* A logged in user should be able to create an application
  * When I'm on the / page:
    * I can create and submit a new application by click "+" on the "new" card 
 * When I'm on the /application/:applicationId page:
    * I can click the app link to open my web application using subdomain
* An app owner should be able to edit their own application
  * when I'm on the /application/:applicationId page
    * I can click edit icon to modify the application name
* An app owner should be able to delete their application
  * when I'm on the /application/:applicationId page
    * I can click delete to delete the current application
* A user should be able to view all their applications on the home page
  * when I'm on the / page
    * I can view all the applications in the system
* A user should be able to view application details
  * when I'm on the /application/:applicationId page
    * I can view the application's files and steps


# Files

* A logged in user should be able to create a file for an application
  * when I'm on the /application/:applicationId page and I click the "FILES"
    * I can upload and submit a file by clicking "upload File" button
* A logged in user should be able to delete a file for an application
  * when I'm on the /application/:applicationId page for a file that I uploaded
    * I can click delete button to delete the file with confirmation
* A user should be able to view all of the files for an application
  * when I'm on the/application/:applicationId page
    * I can view all of the files for the application


# Steps

* A logged in user should be able to create a step for an application
  * when I'm on the /application/:applicationId/steps page, click "STEPS" and I will be redirected to /application/:applicationId/steps page
    * I can fill in and submit a step by clicking "submit" button
* A logged in user should be able to edit a step for an application
  * when I click "Steps" on /application/:applicationId/steps page
    * I can click edit button to edit the file and it will redirect me to /application/:applicationId/steps/:stepId/edit
      * So I can edit name, type, selector, and/or innerHtml and click submit to submit the change
* A logged in user should be able to change order of a step for an application
  * when I click <img width="31" alt="Screenshot 2024-01-04 at 10 24 39 AM" src="https://github.com/selina350/TestTestProject/assets/109104101/5ea5f875-6303-4ddc-8040-b33754913362"> or <img width="26" alt="Screenshot 2024-01-04 at 10 25 57 AM" src="https://github.com/selina350/TestTestProject/assets/109104101/6a8428ab-0325-4e25-85d3-795f444c27ec">, it would move the step by one order.
 
    * I can click edit button to edit the file and it will redirect me to /application/:applicationId/steps/:stepId/edit
      * So I can edit name, type, selector, and/or innerHtml and click submit to submit the change
* A logged in user should be able to delete a step for an application
  * when I'm on the /application/:applicationId/steps page for a step
    * I can click delete to delete the file with confirmation
* A user should be able to view all of the steps for an application
  * when I'm on the/application/:applicationId/steps page
    * I can view all of the files for the application