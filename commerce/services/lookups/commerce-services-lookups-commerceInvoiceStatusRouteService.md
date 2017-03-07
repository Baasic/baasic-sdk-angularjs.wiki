# baasicCommerceInvoiceStatusRouteService

Baasic Commerce Invoice Status Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic Commerce Invoice Status Route Service to obtain a needed routes while other routes will be obtained through HAL. By convention, all route services  use the same function names as their corresponding services.



* * *

### baasicCommerceInvoiceStatusRouteService.create() 

Parses create commerce invoce status route; this URI template does not expose any additional options.


**Example**:
```js
baasicCommerceInvoiceStatusRouteService.create.expand({});              
```


### baasicCommerceInvoiceStatusRouteService.find() 

Parses find commerce invoice status route which can be expanded with additional options. Supported items are: - `searchQuery` - A string value used to identify commerce resources using the phrase search.- `page` - A value used to set the page number, i.e. to retrieve certain commerce subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the commerce property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicCommerceInvoiceStatusRouteService.find.expand({searchQuery: '<search-phrase>'});               
```


### baasicCommerceInvoiceStatusRouteService.get() 

Parses get commerce invoice status route which can be expanded with additional options. Supported items are: - `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicCommerceInvoiceStatusRouteService.get.expand({});               
```


### baasicCommerceInvoiceStatusRouteService.batch.create() 

Parses create commerce invoice status batch route; this route does not expose any additional options


**Example**:
```js
baasicCommerceInvoiceStatusRouteService.batch.create.expand({});
```


### baasicCommerceInvoiceStatusRouteService.batch.remove() 

Parses remove commerce invoice status batch route; this route does not expose any additional options


**Example**:
```js
baasicCommerceInvoiceStatusRouteService.batch.remove.expand({});
```


### baasicCommerceInvoiceStatusRouteService.batch.update() 

Parses remove commerce invoice status batch route; this route does not expose any additional options


**Example**:
```js
baasicCommerceInvoiceStatusRouteService.batch.update.expand({});
```



* * *

**Notes:**
 - Refer to the [Baasic REST API](http://dev.baasic.com/api/reference/home) for detailed information about available Baasic REST API end-points.
 - [URI Template](https://github.com/Baasic/uritemplate-js) syntax enables expanding the Baasic route templates to Baasic REST URIs providing it with an object that contains URI parameters.
 - All end-point objects are transformed by the associated route service.

*(c) 2017 Mono Ltd*

**Author:** Mono Ltd

**License:** MIT 

