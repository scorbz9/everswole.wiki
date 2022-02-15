# Users
| column name     | data type   | details          |
|-----------------|-------------|------------------|
| id              | int         | pk               |
| username        | int         | not null, unique |
| hashed_password | varchar(50) | not null         |