# **`USERS`**

| column name     	| datatype 	| details                   	|
|-----------------	|----------	|---------------------------	|
| `id`              	| integer  	| not null, primary key     	|
| `firstName`        	| string   	| not null,  	                |
| `lastName`      	| string	| not null,                     |
| `email`      	        | string	| not null, unique              |
| `password`      	| string	| not null, unique              |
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

`takenBy` references a `BARTENDERS` object

