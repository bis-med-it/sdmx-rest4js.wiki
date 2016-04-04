## `getDataQuery(parameters)`

### Overview
This function allows to build an SDMX 2.1 RESTful data query.

It takes an `Object` as parameter and the expected properties are:
- `flow` - the id of the dataflow of the data to be returned
- `key` (optional) - the key of the data to be returned (default: `all`)
- `provider` (optional) - the String provider of the data to be returned (default: `all`)
- `start` (optional) - the start period for which data should be returned
- `end` (optional) - the end period for which data should be returned
- `updatedAfter` (optional) - a timestamp that instructs the service to return what has changed since then 
- `firstNObs` (optional) - the number of observations to be returned, starting from the first observation
- `lastNObs` (optional) - the number of observations to be returned, starting from the last observation
- `obsDimension` (optional) - the ID of the dimension to be attached at the observation level (default: `TIME_PERIOD`)
- `detail` (optional) - the desired amount of information to be returned (default: `full`)
- `history` (optional) - Whether previous versions of the data should be returned (default: `false`)

For additional information regarding these parameters and their allowed values, see the [SDMX RESTful specification](https://github.com/sdmx-twg/sdmx-rest/blob/master/v2_1/ws/rest/docs/4_4_data_queries.md#parameters).

### Examples

Create a query for all data belonging to the EXR dataflow:
```javascript
sdmxrest.getDataQuery({flow: "EXR"})
```

Create a query for EXR data, matching values A and Q for the 1st dimension, any value for the 2nd dimension, EUR, SP00 and A for the 3rd, 4th and 5th dimensions respectively:
```javascript
sdmxrest.getDataQuery({flow: "EXR", key: "A+Q..EUR.SP00.A"})
```

It's also possible to create the same query using arrays for the key. This is useful in case you want to pass the values from an HTML Select element for example:
```javascript
sdmxrest.getDataQuery({flow: "EXR", key: [["A", "Q"], "", "EUR", "SP00", "A"]})
```

Create a query for the last observation of the EXR data matching the supplied key:
```javascript
sdmxrest.getDataQuery({flow: "EXR", key: "A.CHF.EUR.SP00.A", lastNObs: 1})
```

Create a query to get what has changed for the matching data since the supplied point in time:
```javascript
sdmxrest.getDataQuery({flow: "EXR", key: "A.NOK.EUR.SP00.A", updatedAfter: "2016-03-17T14:38:00Z"})
```

### Error handling
An error will be thrown in case: 
* the mandatory flow is not supplied or
* a value not compliant with the SDMX 2.1 RESTful specification is supplied for one of the properties

## data.DataDetail

Enumeration that list the allowed values for the data queries' detail property.

```javascript
var DataDetail = require("sdmx-rest").data.DataDetail;
sdmxrest.getDataQuery({flow: "EXR", detail: DataDetail.DATA_ONLY});
```

It is merely a convenience to avoid typos and you can of course pass the value directly, so the code below will give the same result as the one above.

```javascript
sdmxrest.getDataQuery({flow: "EXR", detail: "dataonly"});
```

## data.DataFormat

Enumeration that gives the correct mime types for the various SDMX data formats.

```javascript
var DataFormat = require("sdmx-rest").data.DataFormat;
var requestOptions = {headers: {accept: DataFormat.SDMX_JSON}}
```

It is merely a convenience to avoid typos and you can of course pass the desired mime type directly, so the code below will give the same result as the one above.

```javascript
var requestOptions = {headers: {accept: "application/vnd.sdmx.data+json;version=1.0.0-cts"}}
```

For additional information about the various SDMX mime types, see the [SDMX RESTful specification](https://github.com/sdmx-twg/sdmx-rest/blob/master/v2_1/ws/rest/docs/4_6_conneg.md).


