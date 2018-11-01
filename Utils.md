## `utils.ApiVersion`

Enumeration that lists the various versions of the [SDMX RESTful API](https://github.com/sdmx-twg/sdmx-rest/releases).

```javascript
var ApiVersion = require("sdmx-rest").utils.ApiVersion;
var service = sdmxrest.getService({url: "http://ws-entry-point/", api: ApiVersion.v1_0_1});
```

It is merely a convenience to avoid typos and you can of course pass the desired version directly, so the code below will give the same result as the one above.

```javascript
var ApiVersion = require("sdmx-rest").utils.ApiVersion;
var service = sdmxrest.getService({url: "http://ws-entry-point/", api: "v1.0.1"});
```

## `utils.ApiResources`

Enumeration that lists the valid resources for each version of the [SDMX RESTful API](https://github.com/sdmx-twg/sdmx-rest/releases).

```javascript
var ApiResources = require("sdmx-rest").utils.ApiResources;
var resources = ApiResources.v1_0_1;
```

## `utils.SdmxPatterns`

List of various regular expressions defined in the schemas of the [SDMX RESTful API](https://github.com/sdmx-twg/sdmx-rest/). These can be useful in case you need to validate some SDMX resources.

```javascript
var SdmxPatterns = require("sdmx-rest").utils.SdmxPatterns;
var id = "CL_FREQ";
console.log(SdmxPatterns.NCNameIDType.exec(id));
```
