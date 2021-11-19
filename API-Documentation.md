# API Routes

## Cats
  * When a logged in user clicks a cat status button, a dropdown appears to change the cats' status to "Want to pet", "Pet", or "Currently Petting"
    * `PUT/PATCH /cats/:id(\\d+)`
  * A logged in user may delete a cat they created
    * `DELETE /users/:id(\\d+)/cats`
## CatsLists
  * A logged in user can create a cat list
    * `POST /catlists`
  * A logged in user can edit their cat lists they created
    * `PUT /catlists`
  * A logged in user can delete a cat list they created
    * `DELETE /catlists`
## Reviews
  * A logged in user may delete their review on a cat
    * `DELETE /users/reviews/:id`
  * Bonus:
    * A logged in user may create a review on a cat
      * `POST /cats/id/reviews/new`
    * A logged in user may edit a review on a cat 
      * `PUT/PATCH /reviews/id/edit` 