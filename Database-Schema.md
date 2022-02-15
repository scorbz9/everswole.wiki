# Users
| column name     | data type   | details          |
|-----------------|-------------|------------------|
| id              | int         | pk               |
| username        | int         | not null, unique |
| hashed_password | varchar(50) | not null         |

# Splits
| column name  | data type   | details  |
|--------------|-------------|----------|
| id           | int         | pk       |
| name         | varchar(50) | not null |
| sunday_id    | int         | fk       |
| monday_id    | int         | fk       |
| tuesday_id   | int         | fk       |
| wednesday_id | int         | fk       |
| thursday_id  | int         | fk       |
| friday_id    | int         | fk       |
| saturday_id  | int         | fk       |
| start_date   | date        | not null |
| end_date     | date        | not null |

* `sunday_id` references `days` table
* `monday_id` references `days` table
* `tuesday_id` references `days` table
* `wednesday_id` references `days` table
* `thursday_id` references `days` table
* `friday_id` references `days` table
* `saturday_id` references `days` table

# Days

| column name | data type   | details  |
|-------------|-------------|----------|
| id          | int         | pk       |
| name        | varchar(50) | not null |

# DaysExercises
| column name | data type    | details |
|-------------|--------------|---------|
| id          | int          | pk      |
| day_id      | int          | fk      |
| workout_id  | int          | fk      |
| goal        | varchar(30)  |         |
| actual      | varchar(30)  |         |
| notes       | varchar(500) |         |

* `day_id` references `days` table
* `workout_id` references `workouts` table

# Exercises
| column name | data type   | details          |
|-------------|-------------|------------------|
| id          | int         | pk               |
| name        | varchar(50) | unique, not null |

# Schema Visualized
![Everswole database schema](https://res.cloudinary.com/dzi47txgs/image/upload/v1644887325/capstone-db_bo8log.png)