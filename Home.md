Welcome to the FullStack-Project- wiki!

# `Users`

| column name     | data type		| details	       |
| --------------- |:-------------------:| --------------------:|
|`id`	          | integer	        | not null, primary key|
|`email`	  | string	        | not null, indexed    |
|`first_name`	  | string	        | not null             |
|`last_name`	  | string	        | not null             |
|`session_token`  | string	        | not null, indexed, unique |
|`password_digest`| string	        | not null             |
|`created_at`	  | datetime	        | not null             |
|`updated_at`  	  | datetime	        | not null             |   

* index on `email, unique: true`
* index on `session_token, unique: true`

# `Reviews`

| column name     | data type		|details	       |
| --------------- |:-------------------:| --------------------:|
|`id`	          | integer	        | not null, primary key|
|`body`  	  | string	        | not null, indexed    |
|`rating `	  | string	        |                      |
|`author_id`      | string	        | not null, indexed, unique |
|`business_id `   | string	        | not null, indexed, unique |
|`created_at`	  | datetime	        | not null             |
|`updated_at`  	  | datetime	        | not null             |   

* index on `author_id, business_id`
* `author_id` references users
* `business_id` references businesses
* reviews belongs_to `users` and `businesses`

# `Business`

| column name     | data type		|details	       |
| --------------- |:-------------------:| --------------------:|
|`id`	          | integer	        | not null, primary key|
|`type`  	  | string	        | not null, indexed    |
|`price `	  | string	        | not null             |
|`address `	  | string	        | not null             |
|`city `	  | string	        | not null             |
|`state `	  | string	        | not null             |
|`author_id`      | string	        | not null, indexed, unique |
|`created_at`	  | datetime	        | not null             |
|`updated_at`  	  | datetime	        | not null             |   

* index on `author_id, business_id`
* `author_id` references users
* `business_id` references businesses
* reviews belongs_to `users` and `businesses`