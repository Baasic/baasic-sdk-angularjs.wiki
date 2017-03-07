# baasicCommerceInvoiceStatusService

Baasic Commerce Invoice Status Service provides an easy way to consume Baasic Commerce REST API end-points. In order to obtain a needed routes `baasicCommerceInvoiceStatusService` uses `baasicCommerceInvoiceStatusRouteService`.



* * *

### baasicCommerceInvoiceStatusService.create() 

Returns a promise that is resolved once the create commerce action has been performed; this action creates a new commerce resource.


**Example**:
```js
baasicCommerceInvoiceStatusService.create({  
  name : '<name>',
  abrv: '<abbreviation>',
  description: '<description>'
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicCommerceInvoiceStatusService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of commerce resources matching the given criteria.


**Example**:
```js
baasicCommerceInvoiceStatusService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : '<field>',
  orderDirection : '<asc|desc>',
  search : '<search-phrase>'
})
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicCommerceInvoiceStatusService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the commerce resource.


**Example**:
```js
baasicCommerceInvoiceStatusService.get('<invoice-status-id>')
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicCommerceInvoiceStatusService.update() 

Returns a promise that is resolved once the update commerce action has been performed; this action updates a commerce resource. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicCommerceInvoiceStatusRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(commerceInvoiceStatus);
var uri = params['model'].links('put').href;
```


**Example**:
```js
// commerceInvoiceStatus is a resource previously fetched using get action.
commerceInvoiceStatus.description = '<description>';
baasicCommerceInvoiceStatusService.update(commerceInvoiceStatus)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicCommerceInvoiceStatusService.remove() 

Returns a promise that is resolved once the remove action has been performed. This action will remove a commerce resource from the system if successfully completed. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicCommerceCountryRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(commerceInvoiceStatus);
var uri = params['model'].links('delete').href;
```


**Example**:
```js
// commerceInvoiceStatus is a resource previously fetched using get action.				 
baasicCommerceInvoiceStatusService.remove(commerceInvoiceStatus)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicCommerceInvoiceStatusService.batch.create() 

Returns a promise that is resolved once the create commerce action has been performed; this action creates a new commerce resources.


**Example**:
```js
baasicCommerceInvoiceStatusService.batch.create([{  
  name : '<name>',
  abrv: '<abbreviation>',
  description: '<description>'
}])
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicCommerceInvoiceStatusService.batch.remove() 

Returns a promise that is resolved once the remove commerce action has been performed. This action will remove commerce resources from the system if successfully completed.


**Example**:
```js
baasicCommerceInvoiceStatusService.batch.remove(commerceInvoiceStatusIds)
  .success(function (data) {
    // perform success action here
  })
  .error(function (response, status, headers, config) {
    // perform error handling here
  });		
```


### baasicCommerceInvoiceStatusService.batch.update() 

Returns a promise that is resolved once the update commerce action has been performed; this action updates specified commerce resources.


**Example**:
```js
baasicCommerceInvoiceStatusService.batch.update(commerceInvoiceStatuses)
  .success(function (data) {
    // perform success action here
  })
  .error(function (response, status, headers, config) {
    // perform error handling here
  });
```


### baasicCommerceInvoiceStatusService.routeService() 

Provides direct access to `routeService`.


**Example**:
```js
baasicCommerceInvoiceStatusService.routeService.get.expand(expandObject);
```



* * *

**Notes:**
 - Refer to the [Baasic REST API](http://dev.baasic.com/api/reference/home) for detailed information about available Baasic REST API end-points.
 - All end-point objects are transformed by the associated route service.

*(c) 2017 Mono Ltd*

**Author:** Mono Ltd

**License:** MIT 

