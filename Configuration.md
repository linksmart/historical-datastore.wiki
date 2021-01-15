Historical Datastore is configured using a JSON configuration file, path to which is provided via --conf flag. By default, the server looks for a configuration file at: conf/historical-datastore.json

All configuration fields (except for arrays of objects) can be overridden using environment variables. Below are few examples:

* `HDS_HTTP_BINDPORT=8085`
* `HDS_DATA_BACKEND_TYPE=sqlite`
* ❌HDS_AUTH_AUTHORIZATION_RULES --> setting array of objects is not possible with env var

## Configuration File
A sample configuration file is available at [historical-datastore.json](https://raw.githubusercontent.com/linksmart/historical-datastore/master/sample_conf/historical-datastore.json) and [historical-datastore-auth.json](https://raw.githubusercontent.com/linksmart/historical-datastore/master/sample_conf/historical-datastore-auth.json).

where

-   **`description`**_(string)_ is a human-readable description for the HDS
-   **`dnssdEnabled`**(either _true_ or _false_) is a flag enabling DNS-SD advertisement of the datastore on the network 
-   **`serviceID`** is the client ID used for registering the HDS as MQTT client or Service in  [Service Catalog](https://github.com/linksmart/service-catalog) (see the setting "serviceCatalog"). If not provided, then a random UUID is used.
-   **`http`** is the configuration of HTTP server
    -   **`publicEndpoint`** is the HTTP address used by HDS in public domain
    -   **`bindAddr`** is the HTTP bind address which the server listens on
    -   **`bindPort`** is the HTTP bind port
-   **`registry`** is the configuration of HDS registry
    -   **`backend`** is the configuration of the storage backend
        -   **`type`** is the type of the backend (i.e. currently only `leveldb`)
        -   **`dsn`** is the Data Source Name for storage backend (for `leveldb`, the dsn may be relative or absolute directory path)
-   **`data`** is the configuration of HDS data API
    -   **`backend`** is the configuration of the storage backend
        -   **`type`** is the type of the backend (i.e. currently only `sqlite`)
        -   **`dsn`** is the Data Source Name for storage backend. For more details on SQLite DSN, please refer [DSN for SQlite](https://github.com/linksmart/historical-datastore/wiki/Configuration#DSN-for-sqlite) section. 
    -   **`autoRegistration`** (either _true_ or _false_) is a flag enabling registration of newly submitted data stream automatically to the registry
- **`serviceCatalog`** is the optional server information for a [Service Catalog](https://github.com/linksmart/service-catalog)
	-   **`discover`** is a flag enabling automatic discovery of the Service Catalog
	-   **`endpoint`** is the URL of the Service Catalog HTTP API
	-   **`ttl`** is the TTL for the service registration
    -   **`auth`** is the optional authentication configuration for SC
        -   **`provider`** is the name of a supported auth provider
        -   **`providerURL`** is the URL of the auth provider endpoint
        -   **`username`** user name for SC endpoint
        -   **`password`** password for the SC endpoint
        -   **`serviceID`** client id for the auth provider
-   **`auth`**  is the [Authentication](https://github.com/linksmart/go-sec/wiki/Authentication) configuration
    -   **`enabled`** is a boolean flag enabling/disabling the authentication
    -   **`provider`** is the name of a supported auth provider (i.e. currently only `keycloak`)
    -   **`providerURL`** is the URL of the auth provider endpoint
    -   **`serviceID`** is the ID of the service in the authentication provider (used for validating auth tokens provided by the clients)
    -   **`basicEnabled`** is a boolean flag enabling/disabling Basic Authentication
    -   **`authorization`** - optional, see [authorization configuration](https://github.com/linksmart/go-sec/wiki/Authorization)
## DSN for SQlite
  - A complete description and example DB configurations can be found [in the README of go-sqlite3 driver](https://github.com/mattn/go-sqlite3#connection-string)
  - Each time series corresponds to a table in SQLite database. During insertions involving multiple time series at a time with a higher ingestion rate, it is possible that the HDS might cause `"database is locked"` errors. In order to avoid locking the complete database, it is wise to enable shared cache mode by having `?cache=shared` in the DSN string. In addition, [WAL](http://www.sqlite.org/draft/wal.html) is enabled by appending `?_journal=WAL`. This improves the insertion rate and does not lock the read operations during insertion.
   
           
