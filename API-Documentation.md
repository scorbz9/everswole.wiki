# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Workout Days
* A logged in user may get, add, edit, and delete workout days.

  * `GET /api/days/`
  * `POST /api/<int:user_id>/days/`
  * `PATCH /api/<int:user_id>/days/<int:day_id>/`
  * `DELETE /api/<int:user_id>/days/<int:day_id>/`

## Workout Splits
* A logged in user may get, add, edit, and delete workout splits.

  * `GET /api/<int:user_id>/splits/`
  * `POST /api/<int:user_id>/splits/<int:split_id>/`
  * `PATCH /api/<int:user_id>/splits/<int:split_id>/`
  * `DELETE /api/<int:user_id>/splits/<int:split_id>/`

## Exercises
* A logged in user may get and add exercises.

  * `GET /api/exercises/`
