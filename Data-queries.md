## `getDataQuery(parameters)`

### Overview

This function allows to build an SDMX 2.1 data query.

It takes an `Object` as parameter and the expected properties are:

- `flow` - the id of the dataflow for which data should be returned
- `key` (optional) - the "slices" of the cube to be returned, expressed as key (default: `all`)
- `provider` (optional) - the provider of the data (default: `all`)
- `start` (optional) - the oldest period for which data should be returned
- `end` (optional) - the most recent period for which data should be returned
- `updatedAfter` (optional) - returns only what has changed since the supplied timestamp
- `firstNObs` (optional) - the number of observations to be returned, starting from the first observation
- `lastNObs` (optional) - the number of observations to be returned, starting from the last observation
- `obsDimension` (optional) - the dimension attached to the observations (default: `TIME_PERIOD`)
- `detail` (optional) - the desired amount of information in the response (default: `full`)
- `history` (optional) - Include previous versions of the data (default: `false`)

An SDMX 2.1 data query can often be executed against an SDMX 3.0 service but this will throw an error under certain conditions. In case this happens, an SDMX 3.0 data query can be used instead.

### Examples

Create a query for all data belonging to the EXR dataflow:

```javascript
sdmxrest.getDataQuery({ flow: "EXR" });
```

Create a query for EXR data, matching values A and Q for the 1st dimension, any value for the 2nd dimension, EUR, SP00 and A for the 3rd, 4th and 5th dimensions respectively:

```javascript
sdmxrest.getDataQuery({ flow: "EXR", key: "A+Q..EUR.SP00.A" });
```

It's also possible to create the same query using arrays for the key. This is useful in case you want to pass the values from an HTML Select element for example:

```javascript
sdmxrest.getDataQuery({
  flow: "EXR",
  key: [["A", "Q"], "", "EUR", "SP00", "A"],
});
```

Create a query for the last observation of the EXR data matching the supplied key:

```javascript
sdmxrest.getDataQuery({ flow: "EXR", key: "A.CHF.EUR.SP00.A", lastNObs: 1 });
```

Create a query to get what has changed for the matching data since the supplied time:

```javascript
sdmxrest.getDataQuery({
  flow: "EXR",
  key: "A.NOK.EUR.SP00.A",
  updatedAfter: "2016-03-17T14:38:00Z",
});
```

### Error handling

The function throws an error if:

- the mandatory flow is missing or
- a value not compliant with the SDMX specification is supplied for any of the properties

## data.DataDetail

The list of allowed values for the data detail property.

```javascript
var DataDetail = require("sdmx-rest").data.DataDetail;
sdmxrest.getDataQuery({ flow: "EXR", detail: DataDetail.DATA_ONLY });
```

If you prefer, you can pass the desired value directly:

```javascript
sdmxrest.getDataQuery({ flow: "EXR", detail: "dataonly" });
```

## data.DataFormat

The list of media types of the various SDMX data formats.

```javascript
var DataFormat = require("sdmx-rest").data.DataFormat;
var requestOptions = { headers: { accept: DataFormat.SDMX_JSON } };
```

If you prefer, you can pass the desired media type directly:

```javascript
var requestOptions = {
  headers: { accept: "application/vnd.sdmx.data+json;version=1.0.0-cts" },
};
```

Check the [SDMX specification](https://github.com/sdmx-twg/sdmx-rest/), for more information about the various SDMX media types.
