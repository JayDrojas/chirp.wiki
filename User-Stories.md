# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a the splash page.

## Tweets

### Create Tweet

* As a logged in user, I want to be able to create a tweet.
  * When I'm on the `/main` page:
    * I can create and submit a new tweet.
      * So that I can make my tweet available to my followers.

### View/Read Tweet.

* As a logged in user, I want to be able to view tweets from people I follow.
  * When I'm on the `/` page:
    * I can view a list of tweets that were posted by other users.
      * So that I can browse and see what the people I follow are thinking.

* As a logged in user, I want to be able to view a tweet and its associated Comments
  * When I'm on the `/tweets/:id` page:
    * I can view the content of the tweet, as well as the associated Comments
      * So that I can view the tweet and be able see what people commented on it.

### Updating Tweet

* As a logged in user, I want to be able to edit my Tweet by clicking an Edit button associated with the Tweet.
  * When I'm on the `/tweets`
    * I can click "Edit" to make permanent changes to Tweets I have posted.
      * So that I can fix any errors or add features to my Tweet.

### Deleting 

* As a logged in user, I want to be able to delete my Tweet by clicking a Delete button associated with the Tweet.
  * When I'm on the `/tweets/:id`:
    * I can click "Delete" to permanently delete a Tweets I have submitted.
      * So that when I need to remove a Tweet completely from Twilight, I can.

***

## Comments/Replies

### Read
* As a user or demo user, I can see a specific tweet where I can view all associated Comments of that tweet.
  * so that I can see the most recent Comments.

Acceptance Criteria:

* There should be a nav link to login/signup page
* The list of Comments/Replies should be easy to read and tell apart from one another

### Create
* As a logged in user, I can create a new Comments/Replies for a Tweet.
  * so that I can share my thoughts and and opinions with a specific tweet

Acceptance Criteria:

* The form should clearly indicate what information is necessary
* If the form is submitted with invalid data, the form should re-render with error messages
* If the form is submitted correctly, I should see a renders tweet at the top of my newsfeed

### Update
* As a logged in user, I can edit my Comments
  * so that I can fix errors or update my thoughts on my experience with the specific Tweet

Acceptance Criteria:

* There should be a edit on each Comments/Replies (that the logged in user owns) to display an edit form for the post
* When submitted, an edited post should change without refreshing the page
* Form should be pre-filled with current post content
* If the form is submitted with invalid data, the form should re-render with error messages
  * Post must have at least one character
* If the form is submitted correctly, I should be redirected to Tweet page

### Delete
* As a logged in user, I can delete my own Tweet
  * so that I can remove my own content if I prefer

Acceptance Criteria: 
* Comments by the logged in user should display a delete button
* Confirm that user wants to delete the comment
* Deleted comments should be removed from list without causing a refresh


***
## Follows

### Follow

* As a logged in user, I want to be able to Follow a user
  * When a user is displayed on my page:
    * I can click an "Follow" button to add the user to my follows
      * So that I can see the users tweets

### Unfollow

* As a logged in user, I want to be able to click on a 'Unfollow' button to delete a follow
  * When I'm on the `/users/:id page:
    * I can click "Unfollow" to permanently Unfollow a user
      * So that when I decide I don't want to follow a user I can unfollow.

Acceptance Criteria:

* The follow button should send a post request to record the data to our database