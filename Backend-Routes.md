# HTML
`GET / StaticPagesController#root`

# API Endpoints
### `users` 
* `GET /api/users/:id` - return specific user's page
* `POST /api/users` - sign up for Starva
* `DELETE /api/users/:id` - delete a Starva account

### `workouts` 
* `GET /api/workouts` - returns a workout
* `POST /api/workouts` - upload a workout 
* `DELETE /api/workouts/:id` - delete a workout
* `PATCH /api/workouts/:id` - edit a workout

### `routes`
* `GET /api/routes/` - returns 'My Routes' page
* `GET /api/routes/:id` - returns a specified route 
* `POST /api routes/new` - create a route
* `PATCH /api/routes/:id` - edit a route
* `DELETE /api/routes/:id` - delete a route 

### `session`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out 

### `kudos`
* `POST /api/kudos` - give kudos on a workout 
* `DELETE /api/kudos` - remove kudos from a workout 


