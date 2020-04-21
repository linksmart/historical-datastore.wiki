In this tutorial, we will create three datastreams of different types: number (temperature in the terrace) , boolean (status of lamp in the kitchen) and string (status of the cat lying in hall) and submit three dummy measurements for each. We will use curl as a simple http client but you can use any modern tool such as httpie or Postman for these operations. 

# Create three datastreams
### Temperature Measurement (float)
The resource field is the name of this datastream which must be a valid URI. 
```bash
curl -X POST -i \
  http://localhost:8085/registry/ \
  -d '{ "name": "terrace/temperature", "datatype": "float", "unit": "Cel"}'
```
Response would be as follows:
```bash
HTTP/1.1 201 Created
Location: /registry/terrace/temperature
Vary: Origin
Date: Fri, 07 Jun 2019 09:20:12 GMT
Content-Length: 0
```
The location header is the path to the created datasource :  `/registry/terrace/temperature`
### Lamp Status (Boolean)
```
curl -X POST -i \
  http://localhost:8085/registry/ \
  -d '{ "name": "kitchen/lamp",  "datatype": "bool" }'
```
Response would be as follows
```
HTTP/1.1 201 Created
Location: kitchen/lamp
Vary: Origin
Date: Fri, 07 Jun 2019 09:20:12 GMT
Content-Length: 0
Copy the location header from the response:
```
### Cat behaviour (String)
```
curl -X POST -i \
  http://localhost:8085/registry/ \
  -d '{ "name": "hall/cat",  "datatype": "string" }'
```
Response would be as follows
```
HTTP/1.1 201 Created
Location: hall/cat
Vary: Origin
Date: Fri, 07 Jun 2019 09:20:12 GMT
Content-Length: 0
Copy the location header from the response:
```
### Check the Registry
Query the registry to see what is created:
```bash
curl http://localhost:8085/registry
{
  "url": "/registry",
  "streams": [
    {
      "name": "hall/cat",
      "source": {
        
      },
      "dataType": "string",
      "meta": null,
      "retain": {
        
      }
    },
    {
      "name": "kitchen/lamp",
      "source": {
        
      },
      "dataType": "bool",
      "meta": null,
      "retain": {
        
      }
    },
    {
      "name": "terrace/temperature",
      "source": {
        
      },
      "dataType": "float",
      "unit": "Cel",
      "meta": null,
      "retain": {
        
      }
    }
  ],
  "page": 1,
  "per_page": 100,
  "total": 3
}
```

# Submit Sensor Measurements
Now, submit some sensor values. You can add other SenML fields (e.g. u for unit). You can send the measurements separately or all together. More on the senML measurements can be seen in the [RFC 8428](https://tools.ietf.org/html/rfc8428) 
### All Measurements 
```bash
$curl -X POST \
http://localhost:8085/data/ \
-H 'content-type: application/senml+json' \
-d '[{"n":"terrace/temperature","v":24.5},{"n":"hall/cat","vs":"active"},{"n":"kitchen/lamp","vb":"true"} ]'
```
### Single Measurements
```
$curl -X POST \
  http://localhost:8085/data/dummy/location1/sensor1/temperature \
  -H 'content-type: application/senml+json' \
  -d '[{"n":"hall/ca","vs":"yawning"}]'
```
# Get the Measurements
### Get Measurements from Single Datastream
``` bash
curl http://localhost:8085/data/terrace/temperature
{
   "selfLink":"/data/terrace/temperature?&perPage=1000&sort=desc&from=2020-03-10T17:10:00Z&to=2020-03-10T17:10:30Z&page=1",
   "data":[
      {
         "n":"terrace/temperature",
         "u":"Cel",
         "t":1583860227.5185332,
         "v":19.115799670689995
      }
   ],
   "took":0.000778505
}
```
### Get Measurements for Multiple Datastreams
```
curl http://localhost:8085/data/terrace/temperature,hall/cat,kitchen/lamp?from=2020-03-10T17:10:00Z&to=2020-03-10T17:10:30Z&denormalize=name
{
  "selfLink": "/data/terrace/temperature,hall/cat,kitchen/lamp?&perPage=1000&sort=desc&from=2020-03-10T17:10:00Z&to=2020-03-10T17:10:30Z&page=1&denormalize=n",
  "data": [
    {
      "bn": "hall/cat",
      "t": 1583860227.5456452,
      "vs": "Active"
    },
    {
      "t": 1583860222.5457566,
      "vs": "Yawning"
    },
    {
      "bn": "kitchen/lamp",
      "t": 1583860227.532632,
      "vb": true
    },
    {
      "t": 1583860222.5328066,
      "vb": false
    },
    {
      "bn": "terrace/temperature",
      "u": "Cel",
      "t": 1583860227.5185332,
      "v": 19.115799670689995
    },
    {
      "u": "Cel",
      "t": 1583860222.5185845,
      "v": 20.56714613731785
    }
  ],
  "took": 0.00126406
}
```
Notice that we have used comma separated list of data stream names in the query. In addition, `denormalize=n` [denormalizes](https://tools.ietf.org/html/rfc8428#section-4.6) the name field. More about the query parameters can be found in the [OpenAPI documentation](https://linksmart.eu/swagger-ui/dist/?url=https://raw.githubusercontent.com/linksmart/historical-datastore/master/apidoc/swagger.yaml).