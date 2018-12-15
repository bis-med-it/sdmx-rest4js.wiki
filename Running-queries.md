## `request(Query, Service, Options)` and `request2(Query, Service, Options)`

### Overview

This function executes the supplied query against the supplied service and returns a Promise. When using `request`, the promise returns the response body. When using `request2`, the full HTTP response (i.e. with status and headers in addition to the body) is returned.

The method accepts a query, a service and HTTP options as parameters:
  - `query` - the [data](https://github.com/sosna/sdmx-rest4js/wiki/Data-queries) or [metadata](https://github.com/sosna/sdmx-rest4js/wiki/Metadata-queries) query to be executed
  - `service` - the [service](https://github.com/sosna/sdmx-rest4js/wiki/Services) against which the query should be executed
  - `options` (optional) - additional options for the request (cf. the [whatwg fetch specification](https://fetch.spec.whatwg.org/))

### Examples

Executes the supplied query against the supplied service:
```javascript
sdmxrest.request({flow: "EXR", key: "A.CHF.EUR.SP00.A"}, "ECB")
     .then(function(data) {console.log(data);})
     .catch(function(error) {console.log(error);});
```

When using request2, it is recommended to check the response status first. The [fetch specification](https://github.com/github/fetch#response-metadata) describes in details how responses should be processed, but, in a nutshell, it offers properties such as `status` and `headers`, as well as extraction methods such as `json()` or `text()` to retrieve the response body's content.

```javascript
sdmxrest.request2({flow: "EXR", key: "A.CHF.EUR.SP00.A"}, "ECB")
  .then(function(response) {
    return response.json()
  }).then(function(body) {
    console.log(body)
  }).catch(function(ex) {
    console.log('parsing failed', ex)
  })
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
When using `request`, an error will be thrown in case:
- the query and/or the service are not valid
- the supplied service returned an error when executing the query

When using `request2`, it is up to the caller to check the response status to see whether the request was successful.

## `request(Url, Options)` and `request2(Url, Options)`

### Overview
This function fetches the supplied URL and returns a Promise. When using `request`, the promise returns the response body. When using `request2`, the full HTTP response (i.e. with status and headers in addition to the body) is returned.

- The method accepts a string representing an SDMX 2.1 RESTful URL, and HTTP options as parameters:
  - `url` - a string representing the SDMX 2.1 RESTful URL to be executed
  - `options` (optional) - additional options for the request (cf. the [whatwg fetch specification](https://fetch.spec.whatwg.org/))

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
When using `request`, an error will be thrown in case the supplied service returned an error when executing the query.

When using `request2`, it is up to the caller to check the response status to see whether the request was successful.

## Should I use `request` or `request2`?
Still **undecided between `request` and `request2`**?

Use `request` if all you care about is the SDMX content of the message. `sdmx-rest4js` will extract the content from the HTTP response and will handle any error for you. 

If however, you want to know more about the communication with the service provider (e.g. HTTP response headers, status, etc.), use `request2` instead.

## Can I check the status of a request when using `request2`?

When using `request`, the status of the response is checked before the response's body gets returned to the caller. This does not happen when using `request2`, i.e. no check is performed and it is up to the caller to check whether the request was successful. The function `checkStatus` can be used by a client to perform (part of) these validity checks. `checkStatus` throws an exception in case of errors and therefore, it's good to finish the call with a `catch` block.

```javascript
var sdmxrest = require("sdmx-rest");
var query = sdmxrest.getDataQuery({flow: "EXR", key: "A.CHF.EUR.SP00.A"});
sdmxrest.request2(query, "ECB")
  .then(function(response) {
    sdmxrest.checkStatus(query, response);
    return response.json();
  }).then(function(body) {
    console.log(body);
  }).catch(function(ex) {
    console.log('parsing failed', ex);
  })
```

## Can I check the returned format when using `request2`?
`checkMediaType` allows to verify that the response format is:
- One of the supported SDMX formats;
- In line with what has been requested using the HTTP Accept header.

```javascript
var sdmxrest = require("sdmx-rest");
var query = sdmxrest.getDataQuery({flow: "EXR", key: "A.CHF.EUR.SP00.A"});
var fmt = "application/vnd.sdmx.genericdata+xml;version=2.1";
sdmxrest.request2(query, "ECB", {headers: {accept: fmt}})
  .then(function(response) {
    sdmxrest.checkMediaType(fmt, response);
    return response.text();
  }).then(function(body) {
    console.log(body);
  }).catch(function(ex) {
    console.log('parsing failed', ex);
  })
```