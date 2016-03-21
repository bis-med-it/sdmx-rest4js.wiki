## `request(Query, Service, Options)`

### Overview
This function executes the supplied query against the supplied service and returns a Promise.

It takes a query, a service and HTTP options as parameter:
- `query` - the [data](https://github.com/sosna/sdmx-rest4js/wiki/Data-queries) or [metadata](https://github.com/sosna/sdmx-rest4js/wiki/Metadata-queries) query to be executed
- `service` - the [service](https://github.com/sosna/sdmx-rest4js/wiki/Services) against which the query should be executed
- `options` (optional) - additional options for the request, from the [whatwg fetch specification](https://fetch.spec.whatwg.org/)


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