This page is for future use/organization.
See Main Schema for an entire overview on our schemas.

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
