This page describes the future plan of supporting the Web of Things model for describing IoT devices. 
Historical Datastore (HDS) shall provide the following features
* A Catalog of Things available
* Storage of sensor measurements


# Creating a Things Description
Create a `HTTP POST` request to `http://example-hds.eu/things` with JSON such as the one below
```JSON
{
    "@context": "https://www.w3.org/2019/wot/td/v1",
    "id": "urn:dev:ops:32473-WoTTemp-1234",
    "title": "MyTemperatureSensor",
    "securityDefinitions": {
        "basic_sc": {"scheme": "basic", "in":"header"}
    },
    "security": ["basic_sc"],
    "properties": {
        "current" : { 
            "type": "float",
            "forms": [{
		"href": "https://gw1.iot/temp", 
	         "contentType": "application/senml+json",
		 "op": ["readproperty", "writeproperty"],
		 "security": ["basic_sc"]
	    }],
        }
    }
}
```
The HDS shall reply with `201 CREATED`

# Fetching the Things Description
`HTTP GET` request to `http://example-hds.eu/things` request will get the `20O OK` with the following content
```JSON
[{
    "@context": "https://www.w3.org/2019/wot/td/v1",
    "id": "urn:dev:ops:32473-WoTTemp-1234",
    "title": "MyTemperatureSensor",
    "securityDefinitions": {
        "basic_sc": {"scheme": "basic", "in":"header"}
    },
    "security": ["basic_sc"],
    "properties": {
        "current" : { 
            "type": "float",
            "forms": [{
		"href": "https://gw1.iot/temp", 
	         "contentType": "application/senml+json",
		 "op": ["readproperty", "writeproperty"],
		 "security": ["basic_sc"]
	    }],
        },
        "history" : { 
            "type": "float",
            "forms": [{"href": "/data/urn:dev:ops:32473-WoTTemp-1234","security": ["basic_sc"]}]
        }
    }
}]


```
Notice that `properties/history` is a new attribute.  `properties/history` represents the url at which the observations can be stored.

# Posting observations
Create a `HTTP POST` request to `http://example-hds.eu/data/urn:dev:ops:32473-WoTTemp-1234` with JSON content with senml such as the one below: 
```JSON
[
  {"bn":"urn:dev:ops:32473-WoTTemp-1234","bu":"Cel","t":1579192670, "v":20},
  {"t":1579192675, "v":23.5},
]
```

# Fetching Observations

`HTTP GET` request to `http://example-hds.eu/data/urn:dev:ops:32473-WoTTemp-1234` shall give the [normalized](https://tools.ietf.org/html/rfc8428#section-4.6) senml array as below:
```JSON
[
  {"bn":"urn:dev:ops:32473-WoTTemp-1234","bu":"Cel","t":1579192670, "v":20},
  {"bn":"urn:dev:ops:32473-WoTTemp-1234","bu":"Cel","t":1579192675, "v":23.5},
]
```