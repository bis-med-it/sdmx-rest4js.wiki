## `request(Query, Service, Options)`

### Overview

This function executes the supplied query against the supplied service and returns a Promise.

The method accepts a query, a service and HTTP options as parameters:
  - `query` - the [data](https://github.com/sosna/sdmx-rest4js/wiki/Data-queries) or [metadata](https://github.com/sosna/sdmx-rest4js/wiki/Metadata-queries) query to be executed
  - `service` - the [service](https://github.com/sosna/sdmx-rest4js/wiki/Services) against which the query should be executed
  - `options` (optional) - additional options for the request, from the [whatwg fetch specification](https://github.github.io/fetch/)

### Examples

Executes the supplied query against the supplied service:
```javascript
sdmxrest.request({flow: "EXR", key: "A.CHF.EUR.SP00.A"}, "ECB")
     .then(function(data) {console.log(data);})
     .catch(function(error) {console.log(error);});
```

Executes the supplied query against the supplied service, setting the desired value for the HTTP accept and accept-encoding headers:
```javascript
var DataFormat = require("sdmx-rest").data.DataFormat;
sdmxrest.request({flow: "EXR", key: "A.CHF.EUR.SP00.A"}, "ECB",
     {headers: {accept: DataFormat.SDMX_JSON, "accept-encoding": "gzip"}})
     .then(function(data) {console.log(data);})
     .catch(function(error) {console.log(error);});
```

### Error handling
An error will be thrown in case:
- the query and/or the service are not valid
- the supplied service returned an error when executing the query

## `request(Url, Options)`

### Overview
This function fetches the supplied URL and returns a Promise.

- The method accepts a string representing an SDMX 2.1 RESTful URL, and HTTP options as parameters:
  - `url` - a string representing the SDMX 2.1 RESTful URL to be executed
  - `options` (optional) - additional options for the request, from the [whatwg fetch specification](https://fetch.spec.whatwg.org/)

### Examples

Fetches the supplied URL:
```javascript
sdmxrest.request("http://sdw-wsrest.ecb.europa.eu/service/data/EXR/A.CHF.EUR.SP00.A")
     .then(function(data) {console.log(data);})
     .catch(function(error) {console.log(error);});
```

Fetches the supplied URL, asking the service to return a compressed SDMX-JSON message:
```javascript
var DataFormat = require("sdmx-rest").data.DataFormat;
sdmxrest.request("http://sdw-wsrest.ecb.europa.eu/service/data/EXR/A.CHF.EUR.SP00.A",
     {headers: {accept: DataFormat.SDMX_JSON, accept-encoding: "gzip"}})
     .then(function(data) {console.log(data);})
     .catch(function(error) {console.log(error);});
```

### Error handling
An error will be thrown in case the supplied service returned an error when executing the query