Welcome to the FullStack-Project- wiki!
# Users #

| Column Name     | Data Type     | Details  |
| ------------- |:-------------:| :-----:|
| `id`    |integer| not null, primary key|
| `email`         | string      | not null, indexed, unique |
| `session_token` | string     | not null, indexed, unique |
| `password_digest` | string  | not null |
| `f_name`	| string	| not null |
| `l_name`	| string	| not null |
| `created_at`	| datetime	| not null |
| `updated_at`	| datetime	| not null |
