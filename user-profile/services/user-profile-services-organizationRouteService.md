# baasicOrganizationRouteService

Baasic Organization Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic Organization Route Service to obtain needed routes while other routes will be obtained through HAL. By convention, all route services  use the same function names as their corresponding services.



* * *

### baasicOrganizationRouteService.find() 

Parses find route which can be expanded with additional options. Supported items are: - `searchQuery` - A string referencing organization properties using the phrase or BQL (Baasic Query Language) search.- `page` - A value used to set the page number, i.e. to retrieve certain organization subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the organization property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicOrganizationRouteService.find.expand({searchQuery: '<search-phrase>'});               
```


### baasicOrganizationRouteService.create() 

Parses create route; this URI template does not expose any additional options.


**Example**:
```js
baasicOrganizationRouteService.create.expand({});              
```


### baasicOrganizationRouteService.get() 

Parses get route; this route doesn't expose any properties.


**Example**:
```js
baasicOrganizationRouteService.get.expand({});               
```


### baasicOrganizationRouteService.batch.create() 

Parses create route; this URI template does not expose any additional options.


**Example**:
```js
baasicOrganizationRouteService.batch.create.expand({});              
```


### baasicOrganizationRouteService.batch.remove() 

Parses remove route; this URI template does not expose any additional options.


**Example**:
```js
baasicOrganizationRouteService.batch.remove.expand();              
```


### baasicOrganizationRouteService.batch.update() 

Parses update route; this URI template does not expose any additional options.


**Example**:
```js
baasicOrganizationRouteService.batch.update.expand({});              
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https://github.com/Baasic/baasic-rest-api/wiki) for detailed information about available Baasic REST API end-points.
 - [URI Template](https://github.com/Baasic/uritemplate-js) syntax enables expanding the Baasic route templates to Baasic REST URIs providing it with an object that contains URI parameters.
 - All end-point objects are transformed by the associated route service.







