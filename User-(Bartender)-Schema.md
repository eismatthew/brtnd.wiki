# **`BARTENDERS`**

| column name     	| datatype 	| details                   	|
|-----------------	|----------	|---------------------------	|
| `id`              	| integer  	| not null, primary key     	|
| `firstName`        	| string   	| not null, indexed, unique 	|
| `lastName`      	| string	| not null, indexed, unique     |
| `email`      	        | string	| not null, indexed, unique     |
| `balance`      	| integer	| not null, default: 0          |
| `password` 	        | string   	| not null, minimum: 6          |
| `date`      	        | date	        | not null                  	|


