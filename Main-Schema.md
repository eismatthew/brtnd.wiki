(This page is a temporary combination of both "Event Host" and "Bartender" Schemas)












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