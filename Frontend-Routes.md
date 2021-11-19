# User-facing routes
## `/login`
### Log in page
This page displays a log in form

* `GET /users/log-in`
* `POST /users/log-in`

## `/signup`
This page displays a signup form.

### Sign up page
* `GET /users/sign-up`
* `POST /users/sign-up`

## `/`
This page displays a splash page with navigation options in the header, and redirects the user to a login page if they're not logged in.
* `GET /`
* `GET /cats`
* `GET /catlists`
* `GET users/:id/reviews`
* `GET /user/:id/cats`

## `/catlists`
This page displays all the catlists that the user has created
* `GET /catlists`

## `/cats/new?`
This page allows a user to add a cat and add it to their cats page
* `GET cats/new?`
* `POST cats/new?`

## `/users/:id/cats`
This page displays all the cats that a specific user has created
* `GET /users/:id/cats`
* `POST /cats/edit/:id`

## `/cats`
This page displays a list of all the cats, ordered by date added and links to their page
* `GET /cats`
* `GET /cats/:id`
* `POST /cats`

## `/users`
This page displays a list of all the users authenticated with the page.
* `GET /users`

## `users/:id`
This page displays all of the information about a specific user.
* `GET /cats/:id`
* `GET /catlists`

## `/users/:id/reviews`
This page shows a list of recent reviews from the user.
* `GET /users/:id/reviews`
* `POST /reviews/:id/edit`


