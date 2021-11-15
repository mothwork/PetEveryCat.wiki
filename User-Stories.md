# User Stories

## Users

### Sign Up
As an unregistered and unauthorized user, I want to be able to easily and clearly see a sign up button for new users.

When I'm on the `/signup` page:
* I would like to be able to enter my username/email, password, and a create account button to sign in.
* I would like to be given the option if I am a returning user.
* I would like the website to log me in and redirected to the Cats homepage upon successful completion of the sign-up form.

When I enter invalid data on the sign-up form:
* I would like the website to inform me of the validations I failed to pass, and repopulate the form with entries that I have already filled out (except my password).


### Log in
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
When I'm on the `/login` page:
* I would like to be able to enter my username/email, password, and see a log-in button on a clearly laid out form.



* I would like the website to log me in and be redirected to the home page after a successful sign in.

When I enter invalid data on the log-in form:
* I would like the website to inform me of the validations I failed to pass, and repopulate the form with entries that have I already filled out (except my password).



### Log Out
As a logged in user, I want to easily find the log out button to sign out of my account and be redirected to a `/sign-out` page asking if I would like to be redirected to:
* Home Page or Sign-in Page


***

## Cats

### View Cats

* As a logged in user, I would like to be able to view a list of all the available cats
    * When i'm on the `/cats` page
        * I can view a list of cats and navigate to a specific cat's page

### View Cat

* As a logged in user, I would like to be able to view a list of all the available cats
    * When i'm on the `/cats/:id` page
        * I can view the information about a specific cat

### View Created Cats
		
* As a logged in user, I would like to be able to view a list of cats I have created
    * When I'm on the `/` page:
        * I want to be able to see the cats I have created

### Create Cats

* As a logged in user, I want to be able to post new cats
    * When I'm on the `/cats/new` page:
        * I can submit a new cat
            * So that I can share this cat with the world

### Update Cats

* As a logged in user, I want to be able to edit cats I have created
    * When I'm on the `/cats/:id/edit` page:
        * I can edit the name of a cat

### Delete Cats

* As a logged in user, I want to be able to delete cats I have created
    * When I'm on the `/cats/:id/delete` page:
        * I can remove a cat from the site

***

## CatLists

### Create CatLists
* As a logged in user, I want to be able to create a new CatList
    * When I am on the `/catlists/new` page:
        * I can create and submit a new CatList
            * So that I can bundle specific cats together that do not fall in the default

### Viewing CatLists
* As a logged in user, I want to be able to view my own created cat lists
    * When I am on the `/` page:
        * I can view all of my cat lists
            * So that I can make edits or delete them.
* As a logged in user, I want to be able to view other user’s CatLists
    * When I am on the `/user/:id/catlists` page:
        * I can view the user’s CatLists, and how many cats are in each
            * So that I can see all the cute cats and potentially add them to my own CatLists
* As a logged in user, I want to be able to view the cats within my cat lists
   * When I am on the `/catlists/:id` page:
      * I can view all of the cats contained on in the cat list and see their status
        * So that I can visit an individual cat. 

### Updating CatLists
* As a logged in user, I want to be able to edit my own catlists by clicking the edit button associated with the specific CatList I created
    * When I am on the `/catlists` or `/catlists/:id` page I can click the edit button to make permanent changes
        * So I can fix errors or rename if necessary.

### Deleting CatLists
* As a logged in user, I want to be able to delete my CatLists by clicking the delete button associated with the specific CatList I created
    * When I am on the `/catlists` or `/catlists/:id` page
        * I can click the delete button to permanently delete the CatList I created. 


***
## Reviews

### Create a review
* As a logged in user, I would like to create a review on any cat
  * When I'm on the `users/:id/reviews` page:
    * I can create a review on a cat that I haven't made a review for yet
### View a review
* As a logged in or unauthorized user, I would like to view the reviews that other users and I have made
  * When I'm on the home page:
    * I can view the reviews other users have made
* As a logged in user, I can view my reviews on my-username page
  * When I'm on the `/users/:id/reviews` page:
    * I can view my own reviews
    * I can see an edit and delete buttons for each review
### Edit a review
* As a logged in user, I can edit the reviews I have made on cats
  * When I'm on the `users/:id/reviews` page,
    * I can click on edit and edit my review
      * I can save my changes
      * I can cancel my changes and it will return the previous data
### Delete a review
* As a logged in user, I can delete the reviews I have made on cats
  * When I'm on the `users/:id/reviews` page,
    * I can click on a delete button for a review, and it will ask for confirmation
      * If I confirm, it will delete the review
      * If I cancel, it will return me to `/users/:id/reviews` page with all the previous data