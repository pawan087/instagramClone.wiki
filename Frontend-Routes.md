## `/`
### Splash Page

This page displays a Login form if the user is not authenticated

If the user is authenticated, It will show the Photo feed

* `GET /`

* `POST /login`


## `/sign-up`
Sign-up page
 
This page displays a Signup form
 
* `GET /sign-up`
 
* `POST /sign-up`

## `/:userProfile`

Browsing through a user's feed or your feed

* `GET /:userProfile`

Editing Your feed

* `POST /:userProfile`

* `PUT /:userProfile`

* `DELETE /:userProfile`


## `/image/:id`

An individual image page

* `GET /image/:id`


## `/results`

* `GET /results`

If there were no results, redirect to home


## `/directInbox`

The logged in users message inbox

* `GET /directInbox`

* `POST /directInbox`

* `DELETE /directInbox`
