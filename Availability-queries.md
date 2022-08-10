## `getAvailabilityQuery(parameters)`

### Overview

This function allows to build an SDMX 2.1 availability query.

It takes an `Object` as parameter. The expected properties are:

- `flow` - the id of the dataflow for which data should be returned
- `key` (optional) - the "slices" of the cube to be returned, expressed as key (default: `all`)
- `provider` (optional) - the provider of the data (default: `all`)
- `component` (optional) - the id of the dimension for which to obtain availability information (default: `all`)
- `start` (optional) - the oldest period for which data should be returned
- `end` (optional) - the most recent period for which data should be returned
- `updatedAfter` (optional) - returns only what has changed since the supplied timestamp
- `mode` (optional) - the possible processing modes (default: `exact`)
- `references` (optional) - the references to be returned (default: `none`)

For more information about these parameters, check the [SDMX RESTful specification](https://github.com/sdmx-twg/sdmx-rest/).

### Examples

Create an availability query for the EXR dataflow:

```javascript
sdmxrest.getAvailabilityQuery({ flow: "EXR" });
```

### Error handling

The function throws an error when:

- `flow` is missing
- a value not compliant with the SDMX specification is supplied for any of the properties

## availability.AvailabilityMode

The allowed values for the `mode` property.

```javascript
var mode = require("sdmx-rest").availability.AvailabilityMode;
sdmxrest.getAvailabilityQuery({ flow: "EXR", mode: AvailabilityMode.EXACT });
```

You can also pass the desired value directly:

```javascript
var mode = require("sdmx-rest").availability.AvailabilityMode;
sdmxrest.getAvailabilityQuery({ flow: "EXR", mode: "exact" });
```

## availability.AvailabilityReferences

The allowed values for the `references` property.

```javascript
var mode = require("sdmx-rest").availability.AvailabilityReferences;
sdmxrest.getAvailabilityQuery({
  flow: "EXR",
  references: AvailabilityReferences.CODELIST,
});
```

You can also pass the desired value directly:

```javascript
var mode = require("sdmx-rest").availability.AvailabilityReferences;
sdmxrest.getAvailabilityQuery({
  flow: "EXR",
  references: "codelist",
});
```
