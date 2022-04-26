# Backend
The Heal Meal website provides APIs for creating users and ordering scrumptious food from an exquisite menu.

## APIs

The APIs are listed below:
|API                        | Description
|----------------------------|-----------------------------------------------------------------------------|
|* `POST /api/register`      |Pushes User registry data to database for further authentication.
|* `POST /api/login`         |Verifies the authenticity of the information provided and creates a JWT token when info is authentic
|* `GET /api/user`          |Fetches the data of the user when user is logged else returns unauth meggase
|* `POST /api/logout`        |Expires the JWT token and logs out the user.
|* `POST /api/addtocart`|Take in the name of the food product runs a query for it in the products table and adds the product to the user cart
|* `POST /api/clearcart`|Clears the user cart by removing all the items in the cart
|* `GET /api/cart`| Fetches the list of food products contained in the cart
|* `GET /api/orders`| Fetches the list of orders done by the registered user
|* `GET /api/products`| Fetches the list of food products on the menu/DB.
|* `POST /api/buycart`| Checks out the list of products from the cart and migrates them to previous orders.
|* `POST /api/clearorders`| Clears out the history of previous orders of a registered user.

## SignUp and Login APIs

### `POST /api/register`

Request Body
```
{
    "first_name": "test_firstname",
    "last_name": "test_lastname",
    "email": "testuser@test.com",
    "password": ********
}
```
Response body
```
{
	"message" : "Successfully Registered",
}
```
Restrictions:
* Email ID is unique.
* Password and Email are required


### `POST /api/login`

Request Body
```
{
    "email": "testuser@test.com",
    "password": ********
}
```
Response body
```
{
	"message" : "user not found",
}
```
```
{
	"message" : "incorrect password",
}
```
```
{
	"message" : "could not log in",
}
```
```
{
	"message" : "successfully logged in",
}
```
### `GET /api/user`

Request Body
```
nil
```
Response body
```
{
	"message" : "Unauthenticated",
}
```
```
{

    "id": 39,
    "firstname": "sandeep",
    "lastname": "kalyan",
    "email": "a@a",
    "password": "JDJhJDE0JHdSeXNWYnBLY1VXLzlwUlVJa2QzOS43TmVMSmJwSm1IdDhYMDliVUJuNGw3Lkx5Z1Z2QXNx",
    "Cart": [],
    "Orders": []

}
```
|Parameters|Representation|
|----------|--------------|
|"id"      | Returns the id of the user in the database|
|"firstname"| Returns the first name of the user|
|"lastname"| Returns the last name of the user|
|"email".  | Returns the email of the registered user |
|"password"| Returns the hashed password of the user |
|"Cart".   | Returns the list of items in the cart of the user in the form of JSON |
|"Orders". | Returns the list of previous orders of the registered user|

API Demo

Success Response

*******************************************

Failure Responce

*******************************************


### `POST /api/logout`

Response body

```
{
    "message" : "logout successful",
}
```

API Demo

Response

*******************************************

### `POST /api/addtocart`

Request body
```
{
    "name":"food_item_name"
}
```

Response body
```
{
    "message":"item successfully added to cart"
}
```
API response

*****************************************************
### `POST /api/clearcart`

Response body
```
{
    "message":"cart successfully cleared"
}
```
API response

*****************************************************

### `POST /api/buycart`

Response body
```
{
    "message":"Unauthenticated"
}
```
```
{
    "message":"successfully Ordered Cart"
}
```

API response

*****************************************************

### `POST /api/clearorders`

Response body
```
{
    "message":"Unauthenticated"
}
```
```
{
    "message":"successfully cleared Orders"
}
```
API response

*****************************************************

### `GET /api/cart`

Response body
```
{
    "message":"unauthenticated"
}
```
```
{
   [
    {
        "id": 4,
        "url": "salad4.png",
        "name": "Cucumber salad",
        "price": 3
    },
    {
        "id": 5,
        "url": "salad5.png",
        "name": "Chicken Caesar Pasta Salad",
        "price": 3
    }
   ]
}
```
Returns a list of food products in the cart.

API Response

***************************************************

### `GET /api/orders`

Response body
```
{
    "message":"unauthenticated"
}
```
```
[
    [
        {
            "id": 1,
            "url": "salad1.png",
            "name": "Broccoli Salad",
            "price": 8
        },
        {
            "id": 2,
            "url": "salad2.png",
            "name": "Potato Salad",
            "price": 4
        },
        {
            "id": 3,
            "url": "salad3.png",
            "name": "Quinoa Taco Salad",
            "price": 5
        },
        {
            "id": 4,
            "url": "salad4.png",
            "name": "Cucumber salad",
            "price": 3
        }
    ],
    [
        {
            "id": 4,
            "url": "salad4.png",
            "name": "Cucumber salad",
            "price": 3
        },
        {
            "id": 5,
            "url": "salad5.png",
            "name": "Chicken Caesar Pasta Salad",
            "price": 3
        }
    ]
]
```
Returns a list of carts of food items checked out before.

API Response

***************************************************


### `GET /api/products`

Response Body
```
[
    {
        "id": 1,
        "name": "Broccoli Salad",
        "price": 8,
        "url": "salad1.png"
    },
    {
        "id": 2,
        "name": "Potato Salad",
        "price": 4,
        "url": "salad2.png"
    },
    {
        "id": 3,
        "name": "Quinoa Taco Salad",
        "price": 5,
        "url": "salad3.png"
    },
    {
        "id": 4,
        "name": "Cucumber salad",
        "price": 3,
        "url": "salad4.png"
    },
    {
        "id": 5,
        "name": "Chicken Caesar Pasta Salad",
        "price": 3,
        "url": "salad5.png"
    },
    {
        "id": 6,
        "name": "Egg Avocado Salad",
        "price": 3,
        "url": "salad6.png"
    },
    .
    .
    .
    .
    .
    {
        "id": 17,
        "name": "Shrimp Marinara",
        "price": 15,
        "url": "main5.png"
    },
    {
        "id": 18,
        "name": "Chicken Florentine",
        "price": 18,
        "url": "main6.png"
    }
]
```

Returns a list of food items in the DB

API Response

 **********************************************
