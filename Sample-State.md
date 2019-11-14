## Summaries:
### Current Summary Version from Root Reducer:
```javascript
  {
    entities: {
      photos: {},
      users: {},
    },
    session: {
      id: null
    },
    errors: {
      session: []
    }
  }
```
### Users Slice:
### Photos Slice


## Examples
```javascript
{
  entities: {
    users: {
      '1': {
        id: 1,
        user_name: 'Kchen',
        //password_digest: 'EXCLUDE FROM STATE',
        //session_token: 'EXCLUDE FROM STATE',
        library_id: [1, 4, 7],
        follows_id: [ 2, 3, 5, 19]
        first_name: 'Kara',
        last_name: 'Chen',
        location_City: 'Sacramento',
        location_Country: 'United States',
        About: 'Young aspiring fashion photographer',
        website: NA,
        instagram_Username: NA,
        facebook_address: NA,
        Twitter: NA
      }
    },

    pictures: {
      '1': {
        id: 1,
        gallery_id: null
        views: 5,
        rating: 77,
        title: 'Woman in Red',
        description: 'Model shoot at the SF Fashion Show',
        gallery_id: [3, 4],
      }
    },

    categories: {
      '1': {
        id: 1,
        category: 'wildlife',
      }
    },

    galleries: {
      '1': {
        id: 1,
        gallery: 'Birds',
        user_id: 1
      }
    },

  },
  session: {
    currentUser: 'kChen',
    errors: []
  }
}
```