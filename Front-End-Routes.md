# User-facing routes

## `/login`

### Log in page

This page displays a log in form

## `/signup`

This page displays a signup form.

### Sign up page


## `/`

If user is not logged in, this page will redirect user to /login page, else it will display all applications that belong to the current user.



## `/applications/create`

This page will be where the user can create a new application(form).


## `/applications/:applicationId/manage`

This page will be where the owner can manage(get/edit/delete) an application.
This page will be where the owner can manage(get/edit/delete) all files.
This page will be where the owner can manage(get/edit/delete) all steps.



## `/preview`

This page will be where the user can get all items, manage(edit/delete) a menu item for their restaurant.

* `GET /restaurantId/menuItems`
* `PUT /menuItems/menuItemId`
* `DELETE /menuItems/menuItemId`


## /restaurantId/menuItems/new

This page will be where the user can create a menu item for their restaurant.

* `POST /menuItems`


## /search

This page will display the search results if a user searches for a particular restaurant name.

* `GET /restaurants`

## /session

This will be the user account settings page where the user can manage all of their user information, reviews, and restaurants. This page also includes a nav bar, which allows the user to modify their shopping cart, login, and logout.

* `PUT /users/:userId`
* `DELETE /users/:userId`
* `PUT /reviews/:reviewId`
* `DELETE reviews/:reviewId`
* `PUT /restaurants/:restaurantId`
* `DELETE /restaurants/:restaurantId`

## Navbar

* `GET /shoppingCart`
* `DELETE /shoppingCart`
* `GET /shoppingCartItems/:shoppingCartItemId`
* `PUT /shoppingCartItems/:shoppingCartItemId`
* `DELETE /shoppingCartItems/:shoppingCartItemId`
* `GET /login`
* `GET /signup`