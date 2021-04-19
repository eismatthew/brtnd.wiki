# **`USERS`**

| column name     	| datatype 	| details                   	|
|-----------------	|----------	|---------------------------	|
| `id`              	| integer  	| not null, primary key     	|
| `first_name`        	| string   	| not null, indexed, unique 	|
| `last_name`      	| string	| not null, indexed, unique     |
| `email`      	        | string	| not null, indexed, unique     |
| `location`            | string        | not null                      |
| `password_digest` 	| string   	| not null                  	|
| `session_token`   	| string   	| not null, indexed, unique 	|
| `created_at`      	| datetime 	| not null                  	|
| `updated_at`      	| datetime 	| not null                  	|

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


