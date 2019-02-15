# Testing with postman
1. Download postman at https://www.getpostman.com/
1. Start the server with `yarn start:server` in the poodl directory
1. Using the _drop-down menu_ switch to the type of RESTApi you are testing. 
1. Add `http://localhost:3001/api/nameOfAPI` to the _textfield_ next to the call and press _send_.

## Sending a post request
1. Do the above then click the _body_ tab that is right below the _textfield_.
1. Click the _raw_ button that appears.
1. Change _text_ to _JSON_ in the _dropdown menu_ to the right of the _raw_ button.

**JSON Format:**
```json
{
"firstName":"Hot",
"lastName":"Dog"
}
```

**We will most likely be adding swagger so stay tuned.**
# Writing an API
All APIs will be written in server.js until a refactor in the near future.
We are using a REST system. Start all apis with router.get/post/put/delete 
To establish new models in the database add a new model in the models folder.
A better organizational system will be established in the future.
# Connection to the front-end
Use a fetch command to call apis from the front end. Fill the fetch command with api path starting /api/*.
Also include {} filled with info liek method, body, header, etc.
Use a .then to map the response
## Creating new Schema
There has not been a standardized model system yet.

One thing that I know is that you must include the timestamps in the schema which automatically adds a created at and updated at field.

naming properties: use camelCase or underscores_?