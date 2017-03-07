# baasicCommerceCountryRouteService

Baasic Commerce Country Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic Commerce Country Route Service to obtain a needed routes while other routes will be obtained through HAL. By convention, all route services  use the same function names as their corresponding services.



* * *

### baasicCommerceCountryRouteService.find() 

Parses find commerce country route which can be expanded with additional options. Supported items are: - `searchQuery` - A string value used to identify commerce resources using the phrase search.- `page` - A value used to set the page number, i.e. to retrieve certain commerce subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the commerce property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicCommerceCountryRouteService.find.expand({searchQuery: '<search-phrase>'});               
```


### baasicCommerceCountryRouteService.get() 

Parses get route; this route doesn't expose any properties.


**Example**:
```js
baasicCommerceCountryRouteService.get.expand({});               
```


### baasicCommerceCountryRouteService.create() 

Parses create commerce country route; this URI template does not expose any additional options.


**Example**:
```js
baasicCommerceCountryRouteService.create.expand({});              
```


### baasicCommerceCountryRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicCommerceCountryRouteService.parse('<route>/{?embed,fields,options}').expand({embed: '<embedded-resource>'});
```


### baasicCommerceCountryRouteService.batch.create() 

Parses create commerce country batch route; this route does not expose any additional options


**Example**:
```js
baasicCommerceCountryRouteService.batch.create.expand({});
```


### baasicCommerceCountryRouteService.batch.remove() 

Parses remove commerce country batch route; this route does not expose any additional options


**Example**:
```js
baasicCommerceCountryRouteService.batch.remove.expand({});
```


### baasicCommerceCountryRouteService.batch.update() 

Parses remove commerce country batch route; this route does not expose any additional options


**Example**:
```js
baasicCommerceCountryRouteService.batch.update.expand({});
```



* * *

**Notes:**
 - Refer to the [Baasic REST API](http://dev.baasic.com/api/reference/home) for detailed information about available Baasic REST API end-points.
 - [URI Template](https://github.com/Baasic/uritemplate-js) syntax enables expanding the Baasic route templates to Baasic REST URIs providing it with an object that contains URI parameters.
 - All end-point objects are transformed by the associated route service.

*(c) 2017 Mono Ltd*

**Author:** Mono Ltd

**License:** MIT 

