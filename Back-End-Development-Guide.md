- [Mocha tests](#mocha-tests)
- [Testing with postman](#testing-with-postman)
	- [Authorization](#authorization)
	- [Sending a post request](#sending-a-post-request)
- [Writing an API](#writing-an-api)
- [Testing an API](#testing-an-api)
- [Connection to the front-end](#connection-to-the-front-end)
	- [Creating new Schema](#creating-new-schema)

# Mocha tests
To run the mocha tests use:

```bash
yarn test:server
```

to see the code coverage for the mocha tests use

```bash
yarn server:coverage
```

# Testing with postman
1. Download postman at https://www.getpostman.com/
1. Start the server with `yarn start:server` in the poodl directory
1. Using the _drop-down menu_ switch to the type of RESTApi you are testing. 
1. Add `http://localhost:3001/api/nameOfAPI` to the _textfield_ next to the call and press _send_.

## Authorization
With the new authorizations,to test any api you have to add an authorization header.
1. Login with http://localhost:5000/api/admins/login with valid credentials in the format: 

```json
{
	"email":"test@gmail.com",
	"password":"password"
}
```

2. Copy the token field.
3. When making a request that requires authorization, in the headers tab of postman make a key for 'Authorization'
4. Make the value for the key: Bearer TOKEN.

## Sending a post request
NOTE: Many example json objects for any model can be found on another page of the Wiki.
1. Do the above then click the _body_ tab that is right below the _textfield_.
2. Click the _raw_ button that appears.
3. Change _text_ to _JSON_ in the _dropdown menu_ to the right of the _raw_ button.

**JSON Format:**
```json
{
"firstName":"Hot",
"lastName":"Dog"
}
```

See [example json objects](Example-JSON-Objects).

**We will most likely be adding swagger so stay tuned.**
# Writing an API
All APIs will be written in server.js until a refactor in the near future.
We are using a REST system. Start all apis with router.get/post/put/delete 
To establish new models in the database add a new model in the models folder.
A better organizational system will be established in the future.

# Testing an API
We are using a combination of mocha and chai to to test our APIs. While most tests are actually server integration tests because we are hitting a mach server to test them, I will be referring to these tests as unit tests for simplicity and because we are treating them as such in our development life cycle.
An important note when developing tests is that a mockgoose server is setup in all the test files so that no actually changes to our servers need to be made. This will allow greater freedom when testing, but if a server instance is needed for a test, some element of it will need to be saved (often the ID). 
To organize the tests, if an API applies to a model, make a file with the name of that model in the test folder and contain all the tests in that file. Also keep them in over arching describe functions for clarity sake. 

# Connection to the front-end
Use a fetch command to call apis from the front end. Fill the fetch command with api path starting /api/*.
Also include {} filled with info like method, body, header, etc.
Use a .then to map the response
## Creating new Schema
There has not been a standardized model system yet. As the project develops we will see what is needed. In the next sprint many models will be changed to accommodate attaching admins/volunteers/members to seniorCenters.

One thing that I know is that you must include the timestamps in the schema which automatically adds a created at and updated at field.

naming properties: use camelCase
