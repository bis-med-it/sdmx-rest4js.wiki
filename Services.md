## `getService(parameters)`

### Overview

This function creates a pointer to an SDMX REST service.

It takes either a `String` or an `Object` as parameter.

If it is a String, it must be the identifier of a predefined service (see the list [below](https://github.com/sosna/sdmx-rest4js/wiki/Services#predefined-services)).

If it is an Object, the expected properties are:

- `url` - the entry point of the SDMX service
- `id` (optional) - an identifier for the service
- `name` (optional) - a label for the service
- `api` (optional) - the version of the SDMX API offered by the service (default: `latest`)

### Examples

Get a predefined service:

```javascript
sdmxrest.getService("ECB");
```

In case the desired service is not already predefined, an object describing that service can be used instead:

```javascript
sdmxrest.getService({ url: "http://ws-entry-point" });
```

### Error handling

The function throws an error when:

- The supplied string is not the ID of a predefined service
- Or the supplied object does not contain a valid url property.

## Predefined services

The library offers shortcuts to the following services:

- `BIS`: The Bank for International Settlements [provides access](https://stats.bis.org/api-doc/) to its statistical data and metadata.
- `ECB` or `ECB_S`: The [service provided by the European Central Bank](https://sdw-wsrest.ecb.europa.eu/) offers programmatic access to its statistical data and metadata. Use `ECB_S` in case you need secure access over **https**.
- `EUROSTAT`: Eurostat offers [programmatic access to Eurostat data](http://ec.europa.eu/eurostat/web/sdmx-web-services/rest-sdmx-2.1).
- `OECD` or `OECD_S`: The OECD provides access to various of its [datasets](https://data.oecd.org/api/). Use `OECD_S` in case you need secure access over **https**.
- `SDMXGR` or or `SDMXGR_S`: Access any metadata maintained in the [SDMX Global Registry](https://registry.sdmx.org/webservices.html). Use `SDMXGR_S` in case you need secure access over **https**.
- `UNICEF`: UNICEF [offers public indicators](https://sdmx.data.unicef.org/webservice/data.html) on the state of children and women.
- `WB`: The [World Bank provides access](https://wits.worldbank.org/) to international merchandise trade, tariff and non-tariff measures data.

You can get the list of supported services via the `services` array:

```javascript
sdmxrest.services;
```
