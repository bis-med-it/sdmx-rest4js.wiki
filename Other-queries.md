## `getAvailabilityQuery(parameters)`

### Overview
This function allows to build an SDMX 2.1 RESTful data availability query.

It takes an `Object` as parameter and the expected properties are:
- `flow` - the id of the dataflow of the data to be returned
- `key` (optional) - the key of the data to be returned (default: `all`)
- `provider` (optional) - the provider of the data (default: `all`)
- `component` (optional) - the id of the dimension for which to obtain availability information (default: `all`)
- `start` (optional) - the start period for which data should be returned
- `end` (optional) - the end period for which data should be returned
- `updatedAfter` (optional) - instructs the service to return what has changed since the supplied time stamp.
- `mode` (optional) - the possible processing modes (default: `exact`)
- `references` (optional) - the references to be returned (default: `none`)

For additional information regarding these parameters and their allowed values, see the [SDMX RESTful specification](https://github.com/sdmx-twg/sdmx-rest/blob/master/v2_1/ws/rest/docs/4_6_1_other_queries.md).

### Examples

Create an availability query for the EXR dataflow:
```javascript
sdmxrest.getAvailabilityQuery({flow: "EXR"})
```

### Error handling
An error will be thrown in case: 
* the mandatory flow is not supplied or
* a value not compliant with the SDMX 2.1 RESTful specification is supplied for one of the properties

## availability.AvailabilityMode

Enumeration that lists the allowed values for the availability queries' mode property.

```javascript
var mode = require("sdmx-rest").availability.AvailabilityMode;
sdmxrest.getAvailabilityQuery({flow: "EXR", mode: AvailabilityMode.EXACT});
```

It is merely a convenience to avoid typos and you can of course pass the desired value directly.

## availability.AvailabilityReferences

Enumeration that lists the allowed values for the availability queries' references property.

```javascript
var mode = require("sdmx-rest").availability.AvailabilityReferences;
sdmxrest.getAvailabilityQuery({flow: "EXR", references: AvailabilityReferences.CODELIST});
```

It is merely a convenience to avoid typos and you can of course pass the desired value directly.