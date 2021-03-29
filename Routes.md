# Routes
  * GET '/' - serves frontend index.html
  * GET '/^(?!\/?api).*/' - serves frontend index.html when any route that doesn't start /api/ is requested
  * GET '/api/csrf/restore' - adds XSRF-TOKEN cookie during development
  * GET '/signup/' - serves signup form
  * POST '/api/users/ - used to post new user to database 
  * POST '/api/session/' - used by set user action to tell the reducer to update the state as the logged in user, or to login a newly signed up user
  * DELETE '/api/session/'
  * GET '/api/tracks/' - used to request all the tracks from the db
  * GET '/api/tracks/:id - used to request just one user from the state
  * GET '/api/annotations/:lineId' - used to request the annotations related to a specific line id
  * POST '/api/annotations/:lineId - used to create a new annotation related to line id
  * PUT '/api/annotations/:annotationsId' - used to edit an annotation of a specific id
  * DELETE '/api/annotations/:annotationsId' - used to deleted an annotation of a specific id
  * GET '/api/comments/:annotationsId' - used to request from the db all comments related to the track id
  * POST '/api/comments/:annotationsId' - used to create a comment related to a specific track
  * PUT '/api/comments/:commentsId' - use to edit a comment with a specific id
  * DELETE '/api/comments/:commentsId' - use to delete a comment with a specific id
# Bonus Routes
  * GET '/api/likes/:annotationsId' -used to request likes for specific annotations
  * POST '/api/likes/:id' -used to create a like for a specific annotation
  * DELETE '/api/likes/:annotationsId' -used to create a like for a specific annotation
  
  


...more to come ...