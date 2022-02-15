# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Workout Days
* A logged in user may get, add, edit, and delete workout days.

  * `GET /api/days/`
  * `GET /api/days/<int:day_id>/`
  * `POST /api/days/`
  * `PATCH /api/days/<int:day_id>/`
  * `DELETE /api/days/<int:day_id>/`

## Workout Splits
* A logged in user may get, add, edit, and delete workout splits.

  * `GET /api/splits/`
  * `GET /api/splits/<int:split_id>/`
  * `POST /api/splits/<int:split_id>/`
  * `PATCH /api/splits/<int:split_id>/`
  * `DELETE /api/splits/<int:split_id>/`

## Exercises
* A logged in user may get and add exercises.

  * `GET /api/exercises/<int:exercise_id>/`
  * `POST /api/exercises/<int:exercise_id>/`
  * `PATCH /api/exercises/<int:exercise_id>/`
  * `DELETE /api/exercises/<int:exercise_id>/`
