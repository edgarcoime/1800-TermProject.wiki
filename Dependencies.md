## **Project Dependencies**
To install each of the individual dependencies below which you currently don't have please type in a terminal of the project folder.<br>
npm install "name of dependency all in lower case" <br>
eg. <code>npm install axios</code>

or to install all the dependencies that we have required: 
<code>npm install i</code>

### 1. [Axios](https://www.npmjs.com/package/axios)
*  Promise based HTTP client for the browser and node.js used to get API responses in this project.
Alternatively, can be replaced with node-fetch with await async instead. 

### 2. [Body-parser](https://www.npmjs.com/package/body-parser)
* Parse the content that is being rendered on the front end to the server. Storing reminders, creating accounts, etc.

### 3. [EJS](https://www.npmjs.com/package/ejs)
* A Model View method of delivering rendering pages dynamically. Pages are initiated as templates with values that are filled out by either user input, or requests from a database. 

### 4. [Express](https://www.npmjs.com/package/express)
* Web Framework used to handle HTTP Requests such as (POST/GET) as well as routing

### 5. [Express-session](https://www.npmjs.com/package/express-session)
* Provides a method of session management through the usage of session IDs
Prevents the user from having to log in multiple times at every redirect 

### 6. [Mongoose](https://www.npmjs.com/package/mongoose)
* Library to integrate with MongoDB. Used for managing all data pertaining to a user object

### 7. [Passport](https://www.npmjs.com/package/passport)
* Module for authenticating users, as well as hashing and salting the credentials before storing them
into a database. 

submodules of Passport below for further integration with MongoDB <br>
### 8. [Passport-local](https://www.npmjs.com/package/passport-local) <br>
* A strategy for authenticating with a username and password

### 9. [Passport-local-mongoose](https://www.npmjs.com/package/passport-local-mongoose)
*  Simplifies building username and password login with Passport.


