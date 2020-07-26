## BackEnd EndPoints
### Users
* GET /api/signup - creates a new user
* GET /api/signin - creates token to authenticate and login user
* GET /api/signout - removes token and logs out user
* GET /api/profile - reads user information

***
### Blogs
* POST api/blog - creates a new blog (only admin)
* DELETE /api/blog/:slug - deletes a specific blog (only admin)
* PUT /api/blog/:slug - updates a specific blog (only admin)
* GET api/blogs - returns a list of all blogs
* POST api/blogs-categories-tags - returns a list of all blogs, categories and tags
* GET api/blog/:slug- returns a specific blog 
* GET api/blog/photo/:slug- returns photo of a specific blog


***
### Categories 
* POST api/category - creates a new blog category (only admin)
* DELETE /api/category/:slug - deletes a specific category (only admin)
* GET api/categories - retrieves a list of all categories
* GET api/category/:slug - retrieves a specific category


***
### Tags
* POST api/tag - creates a new tag category (only admin)
* DELETE /api/tag/:slug - deletes a specific tag (only admin)
* GET api/tags - retrieves a list of all tags
* GET api/tag/:slug - retrieves a specific tag


​
​

​
