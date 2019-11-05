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
  * `/username`: Displays photos 
  * `/username/galleries`: Displays galleries you gathered.  
    * `/username/galleries/galleryName`: Displays a specific gallery 


  * `/photo/id/title-userFirstName-userLastName`: Displays a specific photo

