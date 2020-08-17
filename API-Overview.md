## HTTP APIS
Historical Datastore REST API exposes the following top-level endpoints:

-   `/registry` - basic CRUD of time series metadata, simple search/filter API.
-   `/data` - populating the datastore with new data (publishing new sensor measurements), retrieving last values of a single and multiple data sources, as well as querying historical data by time and other attributes.

The OpenAPI (Swagger) specification can be explored [here](https://linksmart.eu/swagger-ui/dist/?url=https://raw.githubusercontent.com/linksmart/historical-datastore/master/apidoc/swagger.yaml).

## MQTT Connection
Historical datastore can subscribe to different MQTT topics to fetch different time-series data. This can be achieved by adding a time series registry entry with MQTT connection. An example registry entry with MQTT connection is as follows:
```
{
  "name": "terrace/temperature",
  "dataType": "float",
  "Unit": "Celcius"
  "source": {
     "type": "MQTT",
     "url": "ssl://example.com:8883",
     "topic": "example/terrace/temperature",
     "username": "username",
     "password": "password"
     }
}
```
## GRPC API 
The GRPC API follows the server definitions as defined in [service.proto](https://github.com/linksmart/historical-datastore/blob/master/protobuf/service.proto).

