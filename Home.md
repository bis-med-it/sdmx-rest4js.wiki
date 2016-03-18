sdmx-rest4js allows to easily work with the [SDMX RESTful API](https://github.com/sdmx-twg/sdmx-rest) from a JavaScript application.

In a nutshell, it allows To easily:
- Create data queries, using the `getDataQuery` function;
- Create metadata queries, using the `getMetadataQuery` function;
- Get instances of SDMX RESTful web services against which queries can be executed, using the `getService` function;
- Execute a query against a web service and get the matching data or metadata, using the `request` function;
- Build SDMX RESTful URLs that represent queries to be executed against SDMX RESTful web services, using the `getUrl` function. This is handy, in case you want to execute the query using, say, jQuery;

For additional information, please check the various pages on this wiki.