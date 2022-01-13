## Users
A user that is not logged in can log in or sign up. A user that is logged in can log out.

* Post /api/session
* Post /api/users
* Delete /api/session

## Sodas
A logged in user can create a soda, update, or delete the sodas created by that user. A logged in user can see all sodas posted.

* Post /api/sodas
* Put /api/sodas/:id
* Delete /api/sodas/:id
* Get /api/sodas