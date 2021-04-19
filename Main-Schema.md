This page is a temporary collection of both "User (Event Host)" and "User (Bartender)" Schemas.
***




# **`USERS`**

| column name     	| datatype 	| details                   	|
|-----------------	|----------	|---------------------------	|
| `id`              	| integer  	| not null, primary key     	|
| `firstName`        	| string   	| not null	                |
| `lastName`      	| string	| not null                      |
| `email`      	        | string	| not null, unique              |
| `password`      	| string	| not null, minimum: 6          |
| `balance`      	| integer	| not null, default: 0          |
| `date`      	        | date	        | not null                  	|


# **`ORDERS`**

| column name     	| datatype 	| details                   	|
|-----------------	|----------	|---------------------------	|
| `id`              	| integer  	| not null, primary key     	|
| `orderedBy`      	| integer	| not null, foreign key         |
| `takenBy`        	| integer  	| allow_nil: true, foreign key  |
| `headCount`      	| integer	| not null                      |
| `tier`      	        | string	| not null                      |
| `location`            | string	| not null                      |
| `notes`      	        | string	| not null                      |
| `price`      	        | integer	| not null                      |
| `date`               	| date	        | not null               	|

`orderedBy` references a `USERS` object



# **`BARTENDERS`**

| column name     	| datatype 	| details                   	|
|-----------------	|----------	|---------------------------	|
| `id`              	| integer  	| not null, primary key     	|
| `firstName`        	| string   	| not null, indexed, unique 	|
| `lastName`      	| string	| not null, indexed, unique     |
| `email`      	        | string	| not null, indexed, unique     |
| `balance`      	| integer	| not null, default: 0          |
| `password` 	        | string   	| not null, minimum: 6          |
| `orders`      	| array	        | allow_nil: true               |
| `date`      	        | date	        | not null                  	|

`orders` contains any number of `ORDER` ObjectIds and references an `ORDER` posted by a `USER`