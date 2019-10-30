Normalizing state for ease of access in routes.
```javascript
{
  entities: {
    usersMain: {
      '1': {
        id: 1,
        user_name: 'Kchan',
        //password_digest: 'EXCLUDE FROM STATE',
        //session_token: 'EXCLUDE FROM STATE',
        library_id: [1, 4, 7],
        follows_id: [ 2, 3, 5, 19]
      }
    },
    usersMisc: {
      '1': {
        id: 1,
        user_id: 1,
        first_name: 'Kara',
        last_name: 'Chen',
        location_City: 'Sacramento,
        location_Country: "'United States',
        About: 'Young aspiring fashion photographer',
        website: NA,
        instagram_Username: NA,
        facebook_address: NA,
        Twitter: NA
      }
    },

    pictures: {

    }
  },
  session: {
    currentUser: 'kChan',
    errors: []
  }
}
```