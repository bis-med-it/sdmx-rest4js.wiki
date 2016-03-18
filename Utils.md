## `utils.ApiVersion`

Enumeration that lists the various versions of the [SDMX RESTful API](https://github.com/sdmx-twg/sdmx-rest/releases).

```javascript
var ApiVersion = require("sdmx-rest").utils.ApiVersion;
var service = sdmxrest.getService({url: "http://ws-entry-point/", api: ApiVersion.SDMX_REST_v1_0_1});
```

It is merely a convenience to avoid typos and you can of course pass the desired version directly, so the code below will give the same result as the one above.

```javascript
var ApiVersion = require("sdmx-rest").utils.ApiVersion;
var service = sdmxrest.getService({url: "http://ws-entry-point/", api: "sdmx-rest-v1.0.0"});
```

## `utils.SdmxPatterns`

List of various regular expressions defined in the schemas of the [SDMX RESTful API](https://github.com/sdmx-twg/sdmx-rest/). These can be useful in case you need to validate some SDMX resources.

```javascript
var SdmxPatterns = require("sdmx-rest").utils.SdmxPatterns;
var id = "CL_FREQ";
console.log(SdmxPatterns.NCNameIDType.exec(id));
```
