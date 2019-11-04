  The app will have the following structure at the root.

  * Root
    * App
      - `Navbar`
      - Main Component (see below)
      - `Footer` 
  
  The Main Component will contain the following routes: 

  * `/`: when not logged in
    * Splash
  * `/`: when logged in
    * Home Page (contains events in the community (2 rows ish), recommended photos, )
  * `/login`
    *  Takes you to login form (only when not signed in)
  * `/signup`
    * Takes you to a signup form.
  * `/stats`: Gives your stats for your user
  * `/username`: Displays photos 
  * `/username/galleries`: Displays galleries you gathered.  
    * `/username/galleries/galleryName`: Displays a specific gallery 


  * `/username/groups`: Displays groups you're part of
  * `/username/groups`: Displays groups you're part of
  * `/username/services`: Displays services you offer

  * `/manage/all_photos`: Manage all of your pictures (with additional params). 
  * `/manage/public`: Manage your 'public' pictures. 
  * `/manage/upload`: redirects back to public, and lets you upload a picture. 
  * `/manage/unlist`: Manage your 'unlisted' pictures. 

  * `/manage/limited_access`: Manage your 'limited_access' pictures. 

  * `/photo/id/title-userFirstName-userLastName`: Displays a specific photo

