# User-facing routes
## `/login`
### Log in page
This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`
This page displays a signup form.

### Sign up page
* `GET /signup`
* `POST /signup`

## `/`
This page displays a splash page with navigation options in the header, and redirects the user to a login page if they're not logged in.
* `GET /`
* `GET /cats`
* `GET /catlists`
* `GET /reviews`
* `GET /user/:id/cats`

## `/catlists`
This page displays all the catlists that the user has created
* `GET /catlists`
* `GET /catlists/:id/edit`
* `POST /catlists/:id/edit`

## `/user/:id/cats`
This page displays all the cats that a specific user has created.
* `GET /cats/:id/edit`
* `POST /cats/:id/edit`

## `/cats`
This page displays a list of all the cats, ordered by date added and redirects the user to the login page if they're not logged in.
* `GET /cats`
* `GET /cats/:id`
* `POST /cats`

## `/cats/:id`
This page displays all the information about a specific cat, as well as the various reviews of a petting experience.
* `GET /users/:id`

## `/cats/:id/reviews`
This page allows a user to submit a review of a cat petting experience.
* `POST /cats/:id/reviews`

## `/users`
This page displays a list of all the users authenticated with the page.
* `GET /users/:id`

## `users/:id`
This page displays all of the information about a specific user.
* `GET /cats/:id`
* `GET /catlists/:id`

## `/reviews`
This page shows a list of recent reviews from the user.
* `GET /reviews`
* `GET /reviews/:id`
* `POST /reviews/:id/edit`
* `POST /reviews/:id/delete`


