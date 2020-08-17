Historical Datastore REST API exposes the following top-level endpoints:

-   `/registry` - basic CRUD of time series metadata, simple search/filter API .
-   `/data` - populating the datastore with new data (publishing new sensor measurements), retrieving last values of a single and multiple data sources, as well as querying historical data by time and other attributes.

The OpenAPI (Swagger) specification can be explored [here](https://linksmart.eu/swagger-ui/dist/?url=https://raw.githubusercontent.com/linksmart/historical-datastore/master/apidoc/swagger.yaml).