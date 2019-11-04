## HTML 
  * `GET` `StaticPagesControllers#root`

## API Endpoints
 
#### `users_main`
  * `POST /api/users_main`: creates a new user.

#### `users_profile`
  * `GET /api/users_profile`: returns a user's page. 

#### `sessions` 
  * `POST /api/session`: Log in a user with valid credentials
  * `DELETE /api/session`: Logs out current user

#### pictures table 
  * `GET /api/photos/`: Retrieves pictures filtered by relevant parameters
  * `POST /api/photo`: Uploads a picture 
  * `GET /api/photos/:id`: Retrieves a picture specified by its id.
  * `PATCH /api/photos/:id`: Edits a picture specified by its id.
  * `DELETE /api/photos/:id`: Deletes a picture specified by its id.
