# Users
| column name     | data type   | details          |
|-----------------|-------------|------------------|
| id              | int         | pk               |
| username        | varchar(40) | not null, unique |
| email           | varchar(255) | not null, unique |
| hashed_password | varchar(255) | not null         |

# Splits
| column name  | data type   | details  |
|--------------|-------------|----------|
| id           | int         | pk       |
| name         | varchar(50) | not null |
| user_id      | int         | not null |
| start_date   | date        | not null |
| end_date     | date        | not null |

* `user_id` references `users` table

# Days

| column name | data type   | details  |
|-------------|-------------|----------|
| id          | int         | pk       |
| name        | varchar(50) | not null |
| split_id    | int         |          |

* `split_id` references `splits` table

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
![Everswole database schema](https://res.cloudinary.com/dzi47txgs/image/upload/v1644942065/capstone-db_iop3sx.png)