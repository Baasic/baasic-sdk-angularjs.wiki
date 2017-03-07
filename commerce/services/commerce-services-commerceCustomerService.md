# baasicCommerceCustomerService

Baasic Commerce Customer Service provides an easy way to consume Baasic Commerce REST API end-points. In order to obtain a needed routes `baasicCommerceCustomerService` uses `baasicCommerceCustomerRouteService`.



* * *

### baasicCommerceCustomerService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of commerce resources matching the given criteria.


**Example**:
```js
baasicCommerceCustomerService.find({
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


### baasicCommerceCustomerService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the commerce resource.


**Example**:
```js
baasicCommerceCustomerService.get()
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicCommerceCustomerService.update() 

Returns a promise that is resolved once the update commerce action has been performed; this action updates a commerce resource. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicCommerceCustomerRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(commerceCustomer);
var uri = params['model'].links('put').href;
```


**Example**:
```js
// commerceCustomer is a resource previously fetched using get action.
commerceCustomer.isDefault : true;
baasicCommerceCustomerService.update(commerceCustomer)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicCommerceCustomerService.remove() 

Returns a promise that is resolved once the remove action has been performed. This action will remove a commerce resource from the system if successfully completed. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicCommerceCustomerRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(commerceCustomer);
var uri = params['model'].links('delete').href;
```


**Example**:
```js
// commerceCustomer is a resource previously fetched using get action.				 
baasicCommerceCustomerService.remove(commerceCustomer)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicCommerceCustomerService.routeService() 

Provides direct access to `routeService`.


**Example**:
```js
baasicCommerceCustomerService.routeService.get.expand(expandObject);
```



* * *

**Notes:**
 - Refer to the [Baasic REST API](http://dev.baasic.com/api/reference/home) for detailed information about available Baasic REST API end-points.
 - All end-point objects are transformed by the associated route service.

*(c) 2017 Mono Ltd*

**Author:** Mono Ltd

**License:** MIT 

