This is example data for sending post API calls to the database. You can also just add these in mlab itself.
```json
MEMBER:
{
	"firstName": "Charles",
	"lastName": "Boile",
	"email": "SpecialDiet2@gmail.com",
	"address": "Brooklyn 99",
	"seniorCenter": "123",
	"renewalDate": "Today",
	"specialDiet": ["fish", "chicken nuggets"]
}
sorry peter i just realized i broke this for testing an api call. I changed it for pasting into mlab
ADMINS:
{
	"firstName": "FIRST_NAME",
	"lastName": "LAST_NAME",
	"email": "EMAIL4@email.com",
	"password": "(https://www.browserling.com/tools/bcrypt) with 10 rounds",
	"seniorCenter": "123",
	"superAdmin": "true"
}

SENIOR CENTER:
{
	"name": "NAME",
	"email": "EMAIL@email.com",
	"address": "ADDRESS",
	"phone": "PHONE",
	"operationHours": "HOURS"
}

VOLUNTEER:
{ 
	"firstName": "FIRSTNAME", 
	"lastName": "LASTNAME", 
	"email": "EMAIL@email.com", 
	"seniorCenter": "123" 
}
ACTIVITY/SERVICE
{
	"name":"ice climbing",
	"time":"10AM-12PM",
        "duration":"2 Hours",
	"date":"Saturday",
	"admins":"Bill",
	"volunteers":"Sandy",
	"members":"Peepsuuu",
	"seniorCenter":"123",
        "maxCapacity":"15"
}
```