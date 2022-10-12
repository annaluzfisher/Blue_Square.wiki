#Backend Routes

## HTML

* GET / - StaticPagesController#root

## API Endpoints

### users
* GET /api/user/:id - returns the user's home page with previous transactions and tracking information etc
* POST /api/users - create a new user

### session
* POST api/session - log in
* DELETE api/session - log out

### Reviews

* GET api/review/:reviewid - get review to add 'like'
* POST api/reviews - add a review
* DELETE api/review/:reviewid - to delete review
* PATCH api/reviews/:reviewid - edit a review

### Items

* GET api/item/:itemid - item showpage

### Cart

* GET api/cart/:userid
* POST api/cart


### Collections
* GET api/collections get all department ids and name

### Search

* GET api/search/5 - retrieves only 5 items for search suggestions
* GET api/search - retrieves full search results for results page 

### Likes

* POST api/reviews/:reviewid/likes - add a like
* DELETE api/reviews/:reviewid/likes - remove a like
* PATCH api/reviews/:reviewid/like/:likeid

