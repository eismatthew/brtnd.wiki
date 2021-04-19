# **`USERS`**

| column name     	| datatype 	| details                   	|
|-----------------	|----------	|---------------------------	|
| `id`              	| integer  	| not null, primary key     	|
| `first_name`        	| string   	| not null,  	                |
| `last_name`      	| string	| not null,                     |
| `email`      	        | string	| not null, unique              |
| `created_at`      	| datetime 	| not null                  	|
| `updated_at`      	| datetime 	| not null                  	|

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


