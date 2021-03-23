Starva is a clone of Strava, which is a social media application catered towards triathletes. It allows athletes to upload their workouts and to follow one another and like/comment on other athletes' workouts.  

### 1. Hosting on Heroku (1/19/2021 - 1 Day)

### 2. User Auth/New account creation, login, and guest/demo login (1/19/2021 - 2 Days)
* Users can sign up, sign in, log in, and log out
* Users can use a demo login to try the site 
* Error message when user attempts to sign up 
* Users cannot use certain features without logging in (logging a workout, creating/saving routes)
  * Can only view an athlete's profile and workouts


### 3. Creating Activity Routes using Map (1/21/2021 - 2 Days)
* Create and set up Google Maps API 
* Users can `create` routes by clicking on map 
* Users can input an address to 'start' the route
* Users can click on different locations to connect from the previously clicked location to continue making the route 
* Users can save these routes
  * 'save' button
* Users can `update`/edit previously created routes 
* Users can `delete` routes
* Users can view all of their created routes on their 'My Routes' page

### 4. Saving Workouts (1/25/2021 - 2 Days)
* Users can upload a workout
  * Title of workout
  * Type of workout (A dropdown selection - swim, bike, run)
  * Distance of workout (A dropdown selection of units - yards, meters, miles, kilometers)
  * Includes date/start time of workout (Will use HTML input type calendar and time) 
  * Duration of workout (Hours, Minutes, Seconds)
  * Description of workout

### 5. Dashboard / Workout Feed (1/27/2021 - 2 Days)
* Shows other users' workouts (those that user follows)
* Lists all of a user's workouts
  * Each title links into that workout page
  * Can sort by date

### 6. Profile (1/29/2021 - 2 Days)
* User's Stats 
  * All-Time longest ride/run/swim, total distance, time, elevation, number of rides
  * Same stats listed about for the current year

### 7. Production README.md (1/29/2021 - 1 Day)


Bonus 1. Follows/ Followers (1/26/2021 - 2 Day)
* Search and look up other users / athletes
* Follow / unfollow users / athletes
* Profile will have tabs to click on for list of followers and following 

Bonus 2. Comments / Kudos
* Users can post comments on other users' workouts 
* Display other users' comments on a workout
* Users can give kudos on other users' workouts 
* Display kudos count on a workout

Bonus 3. Social Feed
* Dashboard will be edited to add workouts of those that a user follows
* Has followers and follows, activities for the week 
* Users can see other users' profile
  * Other users do not have access to a user's activity log (authorization)