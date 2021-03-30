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
  * GET '/api/tracks/:id/lines - used to request lines for a track
  
 
  
  


...more to come ...