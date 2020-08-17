## HTTP APIS
Historical Datastore REST API exposes the following top-level endpoints:

-   `/data` - populating the datastore with new data (publishing new sensor measurements), retrieving values of a single and multiple data sources, as well as querying historical/aggregated data based on time.
-   `/registry` - basic CRUD of time series metadata, simple search/filter API.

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
## gRPC API 
The gRPC API follows the server definitions as defined in [service.proto](https://github.com/linksmart/historical-datastore/blob/master/protobuf/service.proto).
This defines two services, namely, `Registry` and `Data`. 

#### Data
gRPC clients can
  - Populate the datastore server with new data (publishing new sensor measurements)
  - Retrieve the values of a single and multiple data sources, as well as querying historical/aggregated data based on time. 
  - Subscribe to a time series to get a continuous stream of measurements.
 
   An example go client can follow/use the methods defined in [data/grpc_client.go](https://github.com/linksmart/historical-datastore/blob/master/data/grpc_client.go)

#### Registry 
gRPC clients can perform CRUD operations and filtering methods for time series metadata.
An example client can follow/use the methods defined in [registry/grpc_client.go](https://github.com/linksmart/historical-datastore/blob/master/registry/grpc_client.go)