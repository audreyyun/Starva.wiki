```js

{
  entities: {
    kudos: {
      1: {
        id: 1,
        activityId: 41,
        userId: 3,
      },

      2: {
        id: 2,
        activityId: 75,
        userId: 27,
      },

      3: {
        id: 3,
        activityId: 5,
        userId: 71,
      },

    },

    routes: {
      1: {
        id: 54,
        routeName: 'First Century: BK to Montauk',
        distance: 125,
        activity: 'bike',
        startLat: 40.69992,
        startLong: -73.93302,
        endLat: 41.07196,
        endLong: -71.85786,
      },
      2: {
        id: 55,
        routeName: 'Home to 9W Market',
        distance: 28.2,
        activity: 'bike',
        startLat: 40.69992,
        startLong: -73.93302,
        endLat: 41.02088,
        endLong: -73.91282,
      },
      3: {
        id: 56,
        routeName: 'NY to Philly',
        distance: 132.5,
        activity: 'bike',
        startLat: 40.69992,
        startLong: -73.93302,
        endLat: 39.93335,
        endLong: -75.15919,
      },

    },

    workouts: { 
      4: { 
        id: 89, 
        athleteId: 7,
        routeId: 65,
        workoutTitle: "4x20 intervals",
        distance: 21,
        duration: "1:00:00",
        description: "felt great today!",
        sport: "bike"
      }, 

      5: { 
        id: 90, 
        athleteId: 8,
        routeId: 34,
        workoutTitle: "Chill job",
        distance: 2.1,
        duration: "00:18:47",
        description: "nice day out",
        sport: "run"
      }, 

      6: { 
        id: 91, 
        athleteId: 9,
        routeId: 29,
        workoutTitle: "400 kick",
        distance: 2000,
        duration: "00:29:31",
        description: "2000 yards",
        sport: "swim"
      },
    },

    users: {
      11: {
        id: 7,
        username: "armystrong", 
        email: "lancey@armstrong.com",
        firstName: "lance",
        lastName: "armstrong",
      },

      12: {
        id: 8,
        username: "ekipchoge", 
        email: "kipchoge@legend.edu",
        firstName: "eliud",
        lastName: "kipchoge",
      },

      13: {
        id: 9,
        username: "cher", 
        email: "itsjustcher@cher.org",
        firstName: "cher",
        lastName: "itsjustcher",
      },
    },

  ui: {
    loading: true/false,
    modal: true/false
  },

  errors: {
    login: ["Incorrect username and/or password"],
    workoutTitle: ["Title cannot be blank"],
    duration: ["Duration cannot be blank"],
    sport: ["Please choose a sport"],
  },
  session: { currentUserId: 7 }
}

```