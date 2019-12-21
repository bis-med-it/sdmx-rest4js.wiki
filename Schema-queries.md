## `getSchemaQuery(parameters)`

### Overview
This function allows to build an SDMX RESTful schema query.

It takes an `Object` as parameter and the expected properties are:
- `context` - the constraints that need to be taken into account, when generating the schema
- `agency` - the maintenance agency
- `id` - the artefact id
- `version` (optional) - the artefact version (default: `latest`)
- `obsDimension` (optional) - the ID of the dimension to be attached at the observation level.
- *explicit* (optional) - For cross-sectional data validation, indicates whether observations are strongly typed (default: false)

For additional information regarding these parameters and their allowed values, see the [SDMX RESTful specification](https://github.com/sdmx-twg/sdmx-rest/blob/master/v2_1/ws/rest/docs/4_5_schema_queries.md).

### Examples

Create a query to get the XML schema for the CBS dataflow maintained by the BIS:
```javascript
sdmxrest.getSchemaQuery({'context': 'dataflow', 'agency': 'BIS', 'id': 'CBS'});
```

### Error handling
An error will be thrown in case: 
* the mandatory properties are not supplied or
* a value not compliant with the SDMX 2.1 RESTful specification is supplied for one of the properties

## schema.SchemaContext

Enumeration that list the allowed values for the schema queries' context property.

```javascript
var context = require("sdmx-rest").schema.SchemaContext;
sdmxrest.getSchemaQuery({'context': context.DATAFLOW, 'agency': 'BIS', 'id': 'CBS'});
```
It is merely a convenience to avoid typos and you can of course pass the value directly.


