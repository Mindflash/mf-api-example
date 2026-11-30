<b>Note:</b> This example application can be run interactively at: http://mindflash.github.io/mf-api-example

<b>Note:</b> Run `docker-compose up` to run this example locally in development mode.

<b>Note:</b> [Documentation](https://hrsolutionsdev.atlassian.net/wiki/x/h4K6AQ) on merge, deploy process.

Mindflash Public API - Documentation
==============

The Mindflash API is a simple REST service that allows clients to carry out simple tasks within their own account
such as managing users, managing user groups, enrolling trainees in courses/series and getting basic reporting
information. These requests are based on very simple HTTP protocol rules in conjunction with the JSON data format.
A sample request and response could look like this:

Request:

	GET https://api.mindflash.com/api/v2/user/333

Response:

	{
	  "id": 333,
	  "name": "Doe, John",
	  "firstName": "John",
	  "lastName": "Doe",
	  "username": "jdoe",
	  "email": "jdoe@yourorg.com",
	  "status": "Active",
	  "type": "Trainee",
	  "isOwner": 0,
	  "groups": []
	}

Authentication
--------------
In order to use the Mindflash API you must first contact customer support to get an API key. This key will allow
you to make secure calls to the API by placing the key in the request header as the `x-mindflash-apikey` field.
A sample request header should look like this:

	Accept:application/json, text/plain, */*
	Accept-Encoding:gzip,deflate,sdch
	x-mindflash-apikey:8442c90ef89745e28620e406

Single-Sign On
--------------
The Authorize User endpoint lets organizations sign trainers and trainees in to Trakstar Learn using their
intranet login. This example shows the workflow.

![SSO Simple Example](api-sso-simple.png?raw=true)

1. The user signs in to the private intranet.
2. The intranet server calls Authorize User to get a sign-in URL.

   ```text
   GET https://api.mindflash.com/api/v2/auth?id=9999

   Response: 200
   {
     userId: 9999,
     userDisplayName: "Joe Black",
     userEmail: "joe.black@yourorganization.com",
     dashboardUrl: "https://yourorg.learn.trakstar.com/connect?d=ExampleDashboardCode_10-0000000000000000000"
   }
   ```

3. The intranet server gives the user the returned URL as-is.
4. The user opens the URL in their browser. Trakstar Learn redeems the code and starts a browser session.

Each sign-in URL is single-use and expires. Call Authorize User again if the URL has been used or has expired.

Request Limits
--------------
API usage is subject to rate limits of 10 requests per 10 seconds per API key.

Command Line Interface
--------------
You can try testing your API key using the terminal window:

	npm install;
	npm run api queryObject.key xxxx-xxxx-xxxx-xxxx queryObject.method POST|GET queryObject.path path queryObject.body.key1 value1 ...

For example, to get the list of users:

	npm run api queryObject.key xxxx-xxxx-xxxx-xxxx queryObject.path /api/v3/user

To update a custom field for a user (for example user called Alex with id: 5056086330525)

	npm run api queryObject.key xxxx-xxxx-xxxx-xxxx queryObject.method POST queryObject.path /api/v3/user/5056086330525 queryObject.body.customField0 "Alex Arbass"

To add group:

	npm run api queryObject.key xxxx-xxxx-xxxx-xxxx queryObject.method POST queryObject.path /api/v3/group queryObject.body.groupName "Alex Arbass Group"

To get user group with id 5064332596370:

	npm run api queryObject.key xxxx-xxxx-xxxx-xxxx queryObject.path /api/v3/group/5064332596370

If you would like call-by-call documentation with examples, please go to http://mindflash.github.io/mf-api-example.
