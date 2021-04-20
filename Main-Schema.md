This page is a collection of both "User (Event Host)" and "User (Bartender)" Schemas.
***




# **`USERS`**

| column name     	| datatype 	| details                   	|
|-----------------	|----------	|---------------------------	|
| `id`              	| integer  	| required: true, primary key   |
| `firstName`        	| string   	| required: true                |	                
| `lastName`      	| string	| required: true                |                   
| `email`      	        | string	| required: true, unique        |
| `password`      	| string	| required: true, minimum: 6    |
| `balance`      	| integer	| required: true, default: 0    |
| `date`      	        | date	        | required: true                |


# **`ORDERS`**

| column name     	| datatype 	| details                   	|
|-----------------	|----------	|---------------------------	| 
| `id`              	| integer  	| required: true, primary key   |
| `orderedBy`      	| integer	| required: true, foreign key   |
| `takenBy`        	| integer  	| required: false, foreign key  |
| `headCount`      	| integer	| required: true, minimum: 1    |
| `tier`      	        | string	| required: true                |
| `location`            | string	| required: true                |
| `notes`      	        | textarea	| required: true                |
| `price`      	        | integer	| required: true                |
| `start_time`      	| date	        | required: true                |
| `end_time`      	| date	        | required: true                |
| `created_at`          | date	        | required: true                |

`orderedBy` references a `USERS` object
`takenBy` references a `BARTENDERS` object



# **`BARTENDERS`**

| column name     	| datatype 	| details                   	|
|-----------------	|----------	|---------------------------	|
| `id`              	| integer  	| not null, primary key     	|
| `firstName`        	| string   	| required: true                |
| `lastName`      	| string	| required: true                |
| `email`      	        | string	| required: true, unique        |
| `balance`      	| integer	| required: true, default: 0    |
| `password` 	        | string   	| not null, minimum: 6          |
| `orders`      	| array	        | required: false               |          
| `date`      	        | date	        | required: true                |

`orders` contains any number of `ORDER` ObjectIds and references an `ORDER` posted by a `USER`