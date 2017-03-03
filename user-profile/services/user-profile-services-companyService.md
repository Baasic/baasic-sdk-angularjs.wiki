# baasicCompanyService

Baasic Company Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic Company Route Service to obtain needed routes while other routes will be obtained through HAL. By convention, all route services use the same function names as their corresponding services.



* * *

### baasicCompanyService.create() 

Returns a promise that is resolved once the create company action has been performed; this action creates a new company resource.


**Example**:
```js
baasicCompanyService.create({
  description : '<description>',
  name : '<name>',
  slug: '<slug>' 
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicCompanyService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of company resources matching the given criteria.


**Example**:
```js
baasicCompanyService.find({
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


### baasicCompanyService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the company resource.


**Example**:
```js
baasicCompanyService.get()
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicCompanyService.remove() 

Returns a promise that is resolved once the remove action has been performed. This action will remove a company resource from the system if successfully completed. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicCompanyRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(company);
var uri = params['model'].links('delete').href;
```


**Example**:
```js
// company is a resource previously fetched using get action.				 
baasicCompanyService.remove(company)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicCompanyService.update() 

Returns a promise that is resolved once the update company action has been performed; this action updates a company resource. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicCompanyRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(company);
var uri = params['model'].links('put').href;
```


**Example**:
```js
// company is a resource previously fetched using get action.
company.description = '<description>';
baasicCompanyService.update(company)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicCompanyService.batch.create() 

Returns a promise that is resolved once the create company action has been performed; this action creates new company resources.


**Example**:
```js
baasicCompanyService.batch.create([{
    description : '<description>',
    name : '<name>',
    slug: '<slug>' 
  }])
  .success(function (data) {
    // perform success action here
  })
  .error(function (response, status, headers, config) {
    // perform error handling here
  });
```


### baasicCompanyService.batch.update() 

Returns a promise that is resolved once the update company action has been performed; this action updates specified company resources.


**Example**:
```js
baasicCompanyService.batch.update(companies)
  .success(function (data) {
    // perform success action here
  })
  .error(function (response, status, headers, config) {
    // perform error handling here
  });
```


### baasicCompanyService.batch.remove() 

Returns a promise that is resolved once the remove action has been performed. This action will remove company resources from the system if successfully completed.


**Example**:
```js
baasicCompanyService.batch.remove(companyIds)
  .success(function (data) {
    // perform success action here
  })
  .error(function (response, status, headers, config) {
    // perform error handling here
  });		
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https://github.com/Baasic/baasic-rest-api/wiki) for detailed information about available Baasic REST API end-points.
 - All end-point objects are transformed by the associated route service.







