## `getMetadataQuery(parameters)`

### Overview
This function allows to build an SDMX 2.1 RESTful metadata query.

It takes an `Object` as parameter and the expected properties are:
- `resource` - the type of structural metadata to be returned
- `agency` (optional) - the agency maintaining the metadata to be returned (default: `all`)
- `id` (optional) - the id of the metadata to be returned (default: `all`)
- `version` (optional) - the version of the metadata to be returned  (default: `latest`)
- `item` (optional) - for item schemes query, the id of the item to be returned (default: `all`)
- `detail` (optional) - the desired amount of information to be returned (default: `full`)
- `references` (optional) - whether to return the artefacts referenced by, or that use, the metadata to be returned  (default: `none`)

For additional information regarding these parameters and their allowed values, see the [SDMX RESTful specification](https://github.com/sdmx-twg/sdmx-rest/blob/master/v2_1/ws/rest/docs/4_3_structural_queries.md).

### Examples

Create a query for all codelists maintained by the ECB:
```javascript
sdmxrest.getMetadataQuery({resource: "codelist", agency: "ECB"});
```

Create a query for the BOP data structure maintained by the IMF, along with all the codelists and concepts used in the data structure:
```javascript
sdmxrest.getMetadataQuery({resource: "datastructure", agency: "IMF", id: "BOP", references: "descendants"});
```

### Error handling
An error will be thrown in case: 
* the mandatory resource is not supplied or
* a value not compliant with the SDMX 2.1 RESTful specification is supplied for one of the properties.

## metadata.MetadataDetail

Enumeration that list the allowed values for the metadata queries' detail property.

```javascript
var MetadataDetail = require("sdmx-rest").metadata.MetadataDetail;
sdmxrest.getMetadataQuery({resource: "datastructure", agency: "IMF", detail: MetadataDetail.ALL_STUBS});
```

It is merely a convenience to avoid typos and you can of course pass the value directly, so the code below will give the same result as the one above.

```javascript
sdmxrest.getMetadataQuery({resource: "datastructure", agency: "IMF", detail: "allstubs"});
```

## metadata.MetadataFormat

Enumeration that gives the correct mime types for the SDMX metadata formats (only one at the moment, but SDMX-JSON for structural metadata should be around the corner).

```javascript
var MetadataFormat = require("sdmx-rest").metadata.MetadataFormat;
var requestOptions = {headers: {accept: MetadataFormat.SDMX_ML_2_1_STRUCTURE}};
```

It is merely a convenience to avoid typos and you can of course pass the desired mime type directly, so the code below will give the same result as the one above.

```javascript
var requestOptions = {headers: {accept: "application/vnd.sdmx.structure+xml;version=2.1"}};
```

## metadata.MetadataReferences

Enumeration that lists the allowed values for the metadata queries' references parameter.

```javascript
var MetadataReferences = require("sdmx-rest").metadata.MetadataReferences;
sdmxrest.getMetadataQuery({resource: "codelist", id: "CL_FREQ", references: MetadataReferences.PARENTS});
```

It is merely a convenience to avoid typos and you can of course pass the desired references directly, so the code below will give the same result as the one above.

```javascript
sdmxrest.getMetadataQuery({resource: "codelist", id: "CL_FREQ", references: "parents"});
```

## metadata.MetadataType

Enumeration that lists the allowed values for the metadata queries' resource parameter.

```javascript
var MetadataType = require("sdmx-rest").metadata.MetadataType;
sdmxrest.getMetadataQuery({resource: MetadataType.CODELIST, id: "CL_FREQ"});
```

It is merely a convenience to avoid typos and you can of course pass the desired resource directly, so the code below will give the same result as the one above.

```javascript
sdmxrest.getMetadataQuery({resource: "codelist", id: "CL_FREQ"});
```
