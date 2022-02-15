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
* `sunday_id` references `days` table