# App deployed on heroku and can be found on: https://webdev-summer2-2018-project.herokuapp.com/

### Instructions to install the client side application:

* clone the repository
* run _npm install_ 
* launch the application in the browser by running _ng serve_ 

### Configurations for client
* If the database is locally hosted, then change the NODE url (located in app/services/const-url.ts) to point to the local server instance.

### Instructions to install the server side application:
* clone the repository
* run _npm install_ 
* set the database details as the local mongoDb instance
* Change allow origins to allow the client URL in server.js
* launch the application in the browser by running _npm start_ 
