# baasicUserEducationService

Baasic User Education Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic User Education Route Service to obtain needed routes while other routes will be obtained through HAL. By convention, all route services use the same function names as their corresponding services.



* * *

### baasicUserEducationService.create() 

Returns a promise that is resolved once the create user education action has been performed; this action creates a new user education resource.


**Example**:
```js
baasicUserEducationService.create({
  organizationName : '<organization-name>',
  summary: '<summary>',
  userId: '<user-id>' 
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicUserEducationService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of user education resources matching the given criteria.


**Example**:
```js
baasicUserEducationService.find({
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


### baasicUserEducationService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the user education resource.


**Example**:
```js
baasicUserEducationService.get()
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicUserEducationService.remove() 

Returns a promise that is resolved once the remove action has been performed. This action will remove a user education resource from the system if successfully completed. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicUserEducationRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(education);
var uri = params['model'].links('delete').href;
```


**Example**:
```js
// education is a resource previously fetched using get action.				 
baasicUserEducationService.remove(education)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicUserEducationService.update() 

Returns a promise that is resolved once the update user education action has been performed; this action updates a user education resource. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicUserEducationRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(education);
var uri = params['model'].links('put').href;
```


**Example**:
```js
// education is a resource previously fetched using get action.
education.degree = '<degree>';
baasicUserEducationService.update(education)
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







