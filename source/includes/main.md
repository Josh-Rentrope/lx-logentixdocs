# Introduction

Welcome to the Logentix API! You can use our API to access Logentix API endpoints, which can get information on various vehicles, routes, and tasks from the database.

We have language bindings in Shell, Javascript, and Python. You can view code logentixs in the dark area to the right, and you can switch the programming language of the logentixs with the tabs in the top right.

# Authentication

> To authorize, use this code:



```python
import Logentix

api = Logentix.authorize('YOUR_TOKEN')
```

```bash
# With shell, you can just pass the correct header with each request
curl "api_endpoint_here"
  -H "Authorization: Token YOUR_TOKEN"
```

> Make sure to replace `YOUR_TOKEN` with your API key.

Logentix uses API keys to allow access to the API.

Logentix expects for the API key to be included in all API requests to the server in a header that looks like the following:

`Authorization: YOUR_TOKEN`

<aside class="notice">
You must replace <code>YOUR_TOKEN</code> with your personal API key.
</aside>

# Vehicles

## Get All Vehicles


```python
import Logentix

api = Logentix.authorize('YOUR_TOKEN')
api.vehicles.get()
```

```bash
curl "http://logentix.com/api/vehicles"
  -H "Authorization: YOUR_TOKEN"
```

```javascript
const Logentix = require('Logentix');

let api = Logentix.authorize('YOUR_TOKEN');
let vehicles = api.vehicles.get();
```

> The above command returns JSON structured like this:

```json
[
  {
    "id": 1,
    "make": "Trucker",
    "model": "Vista",
    "year": 2014,
    "mileage": 16837,
	...
  },...
]
```

This endpoint retrieves all vehicles.

### HTTP Request

`GET http://logentix.com/api/v1/vehicles`


## Get a Specific Vehicle


```python
import Logentix

api = Logentix.authorize('YOUR_TOKEN')
api.vehicles.get(2)
```

```bash
curl "http://logentix.com/api/vehicles/2"
  -H "Authorization: YOUR_TOKEN"
```

```javascript
const Logentix = require('Logentix');

let api = Logentix.authorize('YOUR_TOKEN');
let max = api.vehicles.get(2);
```

> The above command returns JSON structured like this:

```json
{
    "id": 1,
    "make": "Trucker",
    "model": "Vista",
    "year": 2014,
    "mileage": 16837,
	...
}
```

This endpoint retrieves a specific vehicle.

<aside class="warning">Inside HTML code blocks like this one, you can't use Markdown, so use <code>&lt;code&gt;</code> blocks to denote code.</aside>

### HTTP Request

`GET http://logentix.com/vehicles/<ID>`

### URL Parameters

Parameter | Description
--------- | -----------
ID | The ID of the kitten to retrieve

# Logentix Mobile App

## Get Token
```python
import Logentix

api = Logentix.authorize('YOUR_TOKEN')
api.vehicles.get()
```

```bash
curl -X POST -d "username=UserName&password=Password" http://logentix.com/api/vehicles
```

```javascript
const Logentix = require('Logentix');

let api = Logentix.authorize('YOUR_TOKEN');
let vehicles = api.vehicles.get();
```

> The above command returns a string of the Token


### HTTP Request

`POST http://logentix.com/api/v1/vehicles`

### Post Parameters

Parameter | Description
--------- | -----------
username  | The username of the account
password  | The password of the account

<aside class="success">
Remember — a happy vehicle is an authenticated vehicle!
</aside>

## Update Position

This allows you to update the position of your truck on the road. Remember that your user account must have a driver, and that driver must be linked to a vehicle.

```python
import Logentix

api = Logentix.authorize('YOUR_TOKEN')
api.vehicles.get()
```

```bash
curl -H 'Authorization: Token YOUR_TOKEN' -X POST -d "latitude=1&longitude=1" http://logentix.com/WebApp/api/mobile/positionUpdate/
```

```javascript
const Logentix = require('Logentix');

let api = Logentix.authorize('YOUR_TOKEN');
let vehicles = api.vehicles.get();
```

> The above command returns a JSON of the code of the response and a supplementary status field for more details:

```
{
  "status": "OK",
  "code": "200"
}
```


### HTTP Request

`POST http://logentix.com/api/v1/vehicles`

### Post Parameters

Parameter | Description
--------- | -----------
YOUR\_TOKEN | The Token of your account
latitude  | The Latitude of the Truck
longitude  | The Longitude of the Truck

## Update Driver Status

This allows you to update the status of your truck driver.

```python
import Logentix

api = Logentix.authorize('YOUR_TOKEN')
api.vehicles.get()
```

```bash
curl -H 'Authorization: Token YOUR_TOKEN' -X POST -d "value1=true&type=checkedIn" http://logentix.com/WebApp/api/mobile/driverUpdate/
```

```javascript
const Logentix = require('Logentix');

let api = Logentix.authorize('YOUR_TOKEN');
let vehicles = api.vehicles.get();
```

> The above command returns a JSON of the code of the response and a supplementary status field for more details:

```
{
  "status": "Driver Status Updated",
  "code": "200"
}
```


### HTTP Request

`POST http://logentix.com/WebApp/api/mobile/driverUpdate/`

### Post Parameters

Parameter | Description
--------- | -----------
YOUR\_TOKEN | The Token of your account
type  | "checkedIn" to properly use this endpoint, other modes will be available too
value1  | "true" for activating the driver, any other value for deactivation
