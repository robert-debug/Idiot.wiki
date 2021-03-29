# Routes
  * GET '/' - serves frontend index.html
  * GET '/^(?!\/?api).*/' - serves frontend index.html when any route that doesn't start /api/ is requested
  * GET '/api/csrf/restore' - adds XSRF-TOKEN cookie during development
  * GET '/signup/' - serves signup form
  * POST '/api/users/ - used to post new user to database 
  * POST '/api/session/' - used by set user action to tell the reducer to update the state as the logged in user, or to login a newly signed up user
  * DELETE '/api/session/'
  * GET 'api/tracks/' - use to fetch all the tracks from the db
  * GET 'api/tracks/:id


...many more to come ...