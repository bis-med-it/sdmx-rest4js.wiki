## `getUrl(Query, Service)`

### Overview
This function allows to get the SDMX 2.1 RESTful URL representing the query to be executed against the supplied service. This is useful in case you want to execute the query using a library like, say, jQuery.

It takes 3 parameters: a query, a service and an optional flag indicating whether default values should be skipped (default to `false`):
- `query` - the [data](https://github.com/sosna/sdmx-rest4js/wiki/Data-queries) or [metadata](https://github.com/sosna/sdmx-rest4js/wiki/Metadata-queries) query to be executed
- `service` - the [service](https://github.com/sosna/sdmx-rest4js/wiki/Services) against which the query should be executed
- `skipDefaults` - the SDMX RESTful API provides default values for some of its parameters. For example, if not set, the `version` attribute defaults to `all`. Considering that *explicit is better than implicit*, the sdmx-rest4js creates URLs that use the defaults for any unset parameters. It is possible to disable this and get shorter URLs by setting this parameter to `true`.

### Examples

Get the URL representing the query to be executed against the supplied service:
```javascript
sdmxrest.getUrl({flow: "EXR", key: "A.CHF.EUR.SP00.A"}, "ECB");
```

### Error handling
An error will be thrown in case the query and/or the service are not valid. 