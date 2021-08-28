### users
| Column Name | Datatype    | Constraints |
| ----------- | ----------- | ----------- |
| email       | VARCHAR(100)| unique      |
| pw_hash     | TEXT        | not null    |
| name        | VARCHAR(100)| not null    | 

### chefs 
| Column Name | Datatype    | Constraints |
| ----------- | ----------- | ----------- |
| email       | VARCHAR(100)| unique      |
| pw_hash     | TEXT        | not null    |
| name        | VARCHAR(100)| not null    | 
| cuisine     | TEXT        | not null    |
| zipCode     | VARCHAR(5)  | not null    |
| chef_img_url| INT         | not null    |
  

### ratings
| Column Name | Datatype    | Constraints          |
| ----------- | ----------- | -----------          |
| chef_id     | INT         | f_key: ref (chef.id) |
| user_id     | INT         | f_key: ref (users.id)|