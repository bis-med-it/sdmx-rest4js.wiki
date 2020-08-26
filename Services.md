## `getService(parameters)`

### Overview
This function allows to get access to a provider of SDMX 2.1 RESTful web services.

It takes either a `String` or an `Object` as parameter.

If it is a String, it must be the identifier of a predefined service (see the list [below](https://github.com/sosna/sdmx-rest4js/wiki/Services#predefined-services)). 

If it is an Object, the expected properties are:
- `url` - the entry point of the SDMX 2.1 RESTful web service
- `id` (optional) - an identifier for the web service
- `name` (optional) - a label for the web service
- `api` (optional) - the version of the SDMX 2.1 RESTful API offered by the service (default: `latest`)

### Examples

Get a predefined service:
```javascript
sdmxrest.getService("ECB");
```

In case the service to be accessed is not yet predefined, an object with the information necessary to create the service can be passed as parameter:
```javascript
sdmxrest.getService({url: "http://ws-entry-point"});
```

### Error handling
An error will be thrown in case: 
- a string is supplied and it is not the ID of a predefined service
- an object is supplied and it does not contain a valid *url* property.

## Predefined services

The following services have been predefined in the library:
- `ECB` or `ECB_S`: The [web service provided by the European Central Bank](https://sdw-wsrest.ecb.europa.eu/), which offers programmatic access to the statistical data and metadata disseminated via the [ECB Statistical Data Warehouse](https://sdw.ecb.europa.eu/). Use `ECB_S` in case you require secure access over **https**.
- `EUROSTAT`: Eurostat offers [programmatic access to Eurostat data](http://ec.europa.eu/eurostat/web/sdmx-web-services/rest-sdmx-2.1), with the possibility to get a complete list of publicly available datasets, detail the complete structure definition of a given dataset and download a subset of a given dataset or a full dataset.
- `OECD` or `OECD_S`: The Organisation for Economic Co-operation and Development has an [application programming interface (API)](https://data.oecd.org/api/) that provides access to datasets in the catalogue of OECD databases. Use `OECD_S` in case you require secure access over **https**.
- `SDMXGR` or  or `SDMXGR_S`: All the metadata maintained in the SDMX Global Registry (SDMX cross-domain concepts and codelists, Global Data Structure Definitions, etc.) can be retrieved using the [Registry RESTful web service](https://registry.sdmx.org/webservices.html). Use `SDMXGR_S` in case you require secure access over **https**.
- `UNICEF`: UNICEF’s Helix project, initiated by a catalytic fund from the Bill & Melinda Gates Foundation, has implemented public, web-based open data services that share our global public indicators on the state of children and women. These services use the UN (and most public agencies) preferred ISO data standard,  SDMX (Statistical Data and Metadata Exchange), together with internationally shared classifications to provide [globally accessible data for public consumption](https://sdmx.data.unicef.org/webservice/data.html).
- `WB`: The [World Bank provides access](https://wits.worldbank.org/) to international merchandise trade, tariff and non-tariff measures data via an SDMX RESTful API.

It is possible to get the list of supported services using the `services` array:
```javascript
sdmxrest.services
```