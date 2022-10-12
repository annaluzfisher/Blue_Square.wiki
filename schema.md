## USERS

| Users             	| Data Type 	| Details                   	|
|-------------------	|-----------	|---------------------------	|
| `id`              	| BigInt   	| not null, primary key     	|
| `password_digest` 	| string    	| not null,                 	|
| `session_token`   	| string    	| not null, indexed, unique 	|
| `first_name`   	| string    	| not null,  	                |
| `last_name`   	| string    	| not null,  	                |
| `company_name`   	| string    	|                        	|
| `mailing_list`   	| boolean   	| not null, default:false	|
| `email`           	| string    	| not null, indexed, unique 	|
| `created_at`      	| datetime  	| not null,                 	|
| `updated_at`      	| datetime  	| not null                  	|

Has many Reviews
Has one Cart
Has many CartItems through Cart
Has many Likes (i found this review helpful 👍 )

## REVIEWS

| Reviews      	| Data Type 	| Details                                	|
|--------------	|-----------	|----------------------------------------	|
| `id`         	| BigInt   	| not null, primary key                  	|
| `user_id`    	| BigInt   	| not null, foreign key, indexed, unique 	|
| `item_id`    	| BigInt   	| not null, foreign key, indexed, unique 	|
| `body`       	| string    	| not null                               	|
| `created_at` 	| datetime  	| not null,                              	|
| `updated_at` 	| datetime  	| not null                               	|

Belongs to a User
Has many Likes
Belongs to an Item

## LIKES
| Likes        	| Data Type 	| Details                                	|
|--------------	|-----------	|----------------------------------------	|
| `id`         	| BigInt   	| not null, primary key                  	|
| `status` 	| boolean  	| allow null                              	|
| `user_id`    	| BigInt   	| not null, foreign key, indexed, unique 	|
| `review_id`  	| BigInt   	| not null, foreign key, indexed, unique 	|
| `created_at` 	| datetime  	| not null,                              	|
| `updated_at` 	| datetime  	| not null                               	|

Belongs to a Review
Belongs to a User

## ITEMS
| Items         	| Data Type  	| Details                                	|
|---------------	|------------	|----------------------------------------	|
| `id`          	| BigInt    	| not null, primary key                  	|
| `name`        	| string     	| not null                               	|
| `description` 	| string     	| not null                               	|
| `price`       	| BigDecimal 	| not null                               	|
| `discount`    	| BigDecimal 	|                                        	|
| `created_at`  	| datetime   	| not null                               	|
| `updated_at`  	| datetime   	| not null                               	|

Has many Reviews
Has many CartItems
Has many Departments through DepartmentItems

## CART ITEMS

| CartItems    	| Data Type 	| Details                                     	|
|--------------	|-----------	|---------------------------------------------	|
| `id`         	| BigInt   	| not null, primary key                       	|
| `item_id`    	| BigInt   	| not null, foreign key, indexed, unique true 	|
| `cart_id`    	| BigInt   	| not null, foreign key, indexed, unique true 	|
| `created_at` 	| datetime  	| not null                                    	|
| `updated_at` 	| datetime  	| not null                                    	|

Belongs to Cart
Belongs to Item

## CARTS

| Carts        	| Data Type 	| Details                                 	|
|--------------	|-----------	|-----------------------------------------	|
| `id`         	| bigint   	| not null, primary key, indexed, unique  	|
| `user_id`    	| bigint   	| not null, foreign key, indexed, unique  	|
| `created_at` 	| datetime  	| not null                                	|
| `updated_at` 	| datetime  	| not null                                	|

Belongs to User
Has many CartItems through User

## CATEGORIES

| Departments  	| Data Type 	| Details               	|
|--------------	|-----------	|-----------------------	|
| `id`         	| bigint   	| not null, primary key 	|
| `name`       	| string    	| not null              	|
| `activity`   	| boolean    	| not null, default: false      |
| `parent_id` 	| bigint  	|                        	|       	
| `created_at` 	| datetime  	| not null              	|
| `updated_at` 	| datetime  	| not null              	|

Has many Items


## CateogryItems

| CategoryItems 	| Data Type 	| Details                                 	|
|-----------------	|-----------	|-----------------------------------------	|
| `id`            	| bigint   	| not null, primary key, indexed, unique  	|
| `category_id` 	| bigint  	| not null, foreign key, indexed, unique  	|
| `item_id`       	| integer   	| not null, foreign key, indexed, unique  	|
| `created_at`    	| datetime  	| not null                                	|
| `updated_at`    	| datetime  	| not null                                	|

Belongs to Category
Belongs to Item


## Collection

| Departments  	| Data Type 	| Details               	|
|--------------	|-----------	|-----------------------	|
| `id`         	| bigint   	| not null, primary key 	|
| `name` 	| string	| not null                     	|       	
| `created_at` 	| datetime  	| not null              	|
| `updated_at` 	| datetime  	| not null              	|

Has many Collection_Categories
Has many Items through Collection_Categories

## CollectionCategory

| CollectionCategories 	| Data Type 	| Details                                 	|
|-----------------	|-----------	|-----------------------------------------	|
| `id`            	| bigint   	| not null, primary key, indexed, unique  	|
| `collection_id` 	| bigint   	| not null, foreign key, indexed, unique  	|
| `category_id`       	| bigint  	| not null, foreign key, indexed, unique  	|
| `created_at`    	| datetime  	| not null                                	|
| `updated_at`    	| datetime  	| not null                                	|