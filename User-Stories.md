# User Stories
## Users
### Sign Up
  * As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I’m on the /signup page:
      * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site’s functionality
    * When I enter invalid data on the sign-up form: 
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
### Log in
  * As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I’m on the splash page: 
      * I would like to be able to enter my email and password on a clearly laid out form. 
      * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site’s functionality
    * When I enter invalid data on the log-in form:
      * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into. 

### Demo User
  * As a registered and unauthorized user, I would like an easy to find and clear button on the splash page to allow me to visit the site as a guest without signing up or logging in.
    * When I’m on the login section:
      * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site’s features and functionality without needing to stop and enter credentials.
### Log out
  * As a logged out user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
      * I can log out of my account and be redirected to a page displaying recent popular games
      * So that I can easily log out to keep my information secure.
		
## Images
### Create Image
  * As an registered and authorized user, I want to be able to post an image via a “create-an-image” form
    * When I’m on the /images/new page:
      * I would like to be able to enter a title, caption and an image url  
### Read Image
  * As a registered user, I want to be able to click on an image and see its details, and all comments posted
    * When I’m on the /images/:id page:
      * I would like to be able to view the title of the image, the image itself and all comments on that image
### Update Image
  * As a registered and authorized user, I want to be able to edit an image that belongs to me via a “edit-an-image” form
    * When I’m on the images/:id/edit page:
      * I would like to be able to change the title of the image, and the caption
### Delete Image
  * As a registered and authorized user, I want to be able to delete an image that belongs to me using a button
    * When I’m on the /images/:id page:
      * I should be able to see a button that allows me to delete the current image that I am on

## Likes
  * As a logged in user, I want to be able to like an individual picture 
    * Whether I’m viewing the picture in my feed or if I’m viewing the picture on a specific user’s profile
  * As a logged in user, I want to be able to view a picture’s associated like-count
    * I want to be able to view a particular picture’s like-count on my feed as well as in the associated user’s profile
  * As a logged in user I want to be able to unlike an image if I’ve already liked the picture beforehand. 
    * I want the ability to like an image on my main feed as well as on the associated user’s profile page
  * As a logged in user, upon clicking or un-clicking of a heart icon, I want to see some indication of whether I Iiked or disliked an already liked photo by myself

## Commenting on images
  * As a registered and logged-in/authorized user, I want to be able to comment on an image.
    * When I’m on the main page I want to be able to comment from a field at the bottom of each image’s card.
    * When I’m on the image’s page I want to be able to comment from a field in the comments section.
    * On existing comments on both pages I want to be able to edit or delete my comments
  * As a logged-out/unregistered user, I want to be able to view comments on images
    * I will not be able to comment on images
    * I will not be able to edit or delete comments

## Following & Photo feed
  * As a registered and logged-in/authorized user, I want to be able to follow other users
    * When I’m on another user’s profile:
      * I want to be able to see their photo feed
      * I want to be able to follow/unfollow them
      * When I’m on the main page:
        * I want the photo feed to show my followed users
  * As an logged-out/unregistered user, I want to be able to see someone’s profile and their photo feed
    * When I try to follow them it will bring up the log-in/sign-up page or modal
