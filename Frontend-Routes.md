# User-facing routes

## Logged Out Views

If user is NOT logged in, the user login and sign up buttons will display on a splash page.

### `/`

  * `GET /`
  * `GET /login`
  * `GET /signup`

## Logged In Views

If the user IS logged in, they will be redirected to a "/" view exclusively for logged in users (the split dashboard)

### `/`

  * `GET /`
