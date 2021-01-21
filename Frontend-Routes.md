* `Header` will have  a `NavBar` (Note: each page will have a navbar)

* `/`
  * `Homepage`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/dashboard`
* `/users/:userId`
  * `user's ProfileComponent`
  * `user's ActivityComponent`
  Note: Will display user's activities for the week, followers/follow, and all-time statistics
* `/workouts/new`
  * `NewWorkoutForm`
* `/workouts/:id`
  * `workoutComponent`
  * `WorkoutIndex`
    * `WorkoutIndexItem`
    Note: Show each single workout when clicked on from home/dashboard
* `/workouts/:id/edit`
  * `EditWorkoutForm`(Note: will be pre-filled with previous information)
* `/routes`
  * `routeIndex`
    * `routeIndexItem`
  Note: Will display all user's routes
* `/routes/:id/edit`
  * `Route Index Item Container`
* `/routes/new` 
  * `Route Item Container`
  Note: Will render a form to create a new route