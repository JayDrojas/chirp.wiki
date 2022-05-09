# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Tweets

* A logged in user may delete one of their own tweets, removing it from the list of visible tweets without causing a refresh/redirect.

  * `GET /api/tweets/:id`
  * `DELETE /api/tweets/:id`
  * `POST /api/tweets`
  * `PUT /api/tweets/:id`

## Comments

* A logged in user can create, edit, delete a comment.
  
  * `GET /api/comments/`
  * `GET /api/comments/:id/`
  * `DELETE /api/comments/:id/`
  * `POST /api/comments/`
  * `PUT /api/comments/:id/`

## Follows

* A logged in user can follow and unfollow another user.
  
  * `GET /api/follow/:id`
  * `DELETE /api/follow/:id/`
  * `POST /api/follow/`

## User Images

* A logged in user can edit, delete, or create a profile picture.
  
  * `GET /api/user_image/:id`
  * `DELETE /api/user_image/:id/`
  * `POST /api/user_image/`
  * `PUT /api/user_image/:id/`

## Search

* A logged in user will have a have the chance to search for a user to follow or search for a tweet. (bonus)
  
  * `POST /api/library/:userid`
  * `GET /api/library/:userid`
  * `DELETE /api/library/:userid/`

## Tags

* In order to find games based on tags/genre we want to be able to get from tags.
  
  * `GET /api/tags/id`
