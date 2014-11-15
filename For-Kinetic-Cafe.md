

### Overall approach

* The approach taken was to build the REST API while separating out the concerns into different modules. 
* The project structure is intended to be easy-to-follow for any web developer even if they have not built any node-based servers before. [More on structure](Source-Code-Structure)
* The project makes use of Vagrant to create a consistent dev environment, regardless of the developer's machine. This also allows for fast setup of environment for anyone who wishes to contribute.
* The stack involves a MySQL server, exposed to a REST API using Node.js and Express. 
 * The reason for the MySQL server is simulate the experience building a REST API for a client which already has a MySQL database in place.
 * [More details about the stack](Tech-Stack)
* Most of the code in the project is written by me, but the Drink model, route, and test are a contribution of a friend of mine, [conradmuan](https://github.com/conradmuan).
* Please use a REST API explorer such as [Postman](http://www.getpostman.com) to see the existing data to get an idea of the fields for each route

### Completed features

* REST APIs for Users, Drinks, Drink Reviews, and Articles. [More details](API-Routes)
* Basic Authentication is in place for all the exposed REST APIs.
* Unit tests for all exposed REST APIs. These tests run against a seeded test database which is reset between each test case.
* Simple access logging to file.
* Provision script for deployment.

### Future Improvements

* REST API parameter validation (approx 4 hours)
* Complete API documentation for each route (approx 4 hours)
* Unit test coverage report (approx 3 hours)
* Continuous Integration, maybe via [Travis CI](https://travis-ci.org) (unknown time, need to research still)
* Node process manager to ensure the server keeps running. Like [forever](https://github.com/nodejitsu/forever) (approx 2 hours)
* SSL certificates (after buying a cert, approx 4 hours)

### API Endpoints 
* Please use a REST API explorer for these endpoints:
 * http://api.whiskeyround.com/1/users
 * http://api.whiskeyround.com/1/drinks
 * http://api.whiskeyround.com/1/drinkreviews
 * http://api.whiskeyround.com/1/articles

### Complete Documentation
* [Wiki Homepage](https://github.com/rcruz/whiskey-app/wiki)