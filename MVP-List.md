# 1. User login, logout, and Demo
       
       * Users have limited access to the site if not logged in.
       * Most actions will require the user to log in when accessing 
         the site. 
       * The splash page will be a login page. 
       * If logged in, it will show their followers feed
       * There will be a Demo User option when trying to log in
* dd

# 2. Images

       * Logged in users can post images and like other users' images.
       * Logged in users can edit and delete their own images.
       * All users can view images, but logged out users will get a 
         limited feed before being asked to log in.
       * Images will show who posted the image. 
       * Images will show how many likes it has. 

# 3. Likes

       * Logged in users can like an image.
       * Amount of likes is globally viewed. 
       * Votes will be persistent in the database.

# 4. Commenting on Images 

       * Logged in users can add a comment
       * Logged in users can edit or delete their own comment
       * All users can view comments on an image
       * All users can see how many likes a comment has

# 5. Following and Photo feed

       * A logged in user can follow another user. 
       * Every user has a global follower count that is persistent in 
         the database
       * Your personal photo feed will suggest photos from the users 
         you have followed

# 6. Bonus: direct messaging

       * As a logged in user, you can send a message to any other 
         user. 
       * This will use a web-socket so messages can be rendered 
         without 
         having to refresh
       * You are able to put your messages private, so only followers 
         are able to message you. 

# 7. Bonus: hashtags

       * Every image can optionally have tags 
       * Users get recommended images based on both the users they are 
         following and the type of tags for images they have liked.

