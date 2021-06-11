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
  * GET '/api/lines/tracks/:id - used to request a tracks lines
  * GET '/api/comments/tracks/:id - used to request a tracks comments
  * GET '/api/comments/:id - used to request a comment
  * DELETE '/api/comments/:id - used to destroy a comment
  * PUT '/api/comments/:id - used to edit a comment
  * GET '/api/annotations/lines/:id - used to request a lines annotation
  * GET '/api/annotations/:id - used to request a annotation
  * DELETE '/api/annotations/:id - used to destroy a annotation
  * PUT '/api/annotations/:id - used to edit a annotation

 
 