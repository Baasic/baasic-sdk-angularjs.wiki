# baasicUserService

Baasic User Service provides an easy way to consume Baasic User REST API end-points. In order to obtain needed routes `baasicUserService` uses `baasicUserRouteService`.



* * *

### baasicUserService.exists() 

Returns a promise that is resolved once the exists action has been performed. This action checks if user exists in the application.


**Example**:
```js
baasicUserService.exists('<username>')
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});  
```


### baasicUserService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of user resources matching the given criteria.


**Example**:
```js
baasicUserService.find({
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


### baasicUserService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the specified user resource.


**Example**:
```js
baasicUserService.get({
  username : '<username>',
  embed : '<embedded-resource>'
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicUserService.create() 

Returns a promise that is resolved once the create user action has been performed; this action creates a new user.


**Example**:
```js
baasicUserService.create({
  confirmPassword : '<password>',
  email : '<email>',
  password : '<password>',
  sendEmailNotification : true,
  username : '<username>',
  roles: ['<role-name>'],
  additionalProperty: '<additional-property>'  
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicUserService.update() 

Returns a promise that is resolved once the update user action has been performed; this action updates a user. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicUserRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(user);
var uri = params['model'].links('put').href;
```


**Example**:
```js
// user is a resource previously fetched using get action.
user.roles = ['<role-name>', '<new-role-name>'];
user.email = '<new-email>';
baasicUserService.update(user)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicUserService.remove() 

Returns a promise that is resolved once the remove user action has been performed. This action will remove a user from the system if successfully completed. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicUserRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(user);
var uri = params['model'].links('delete').href;
```


**Example**:
```js
// user is a resource previously fetched using get action.				 
baasicUserService.remove(user)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicUserService.unlock() 

Returns a promise that is resolved once the unlock user action has been performed. This action will unlock the user resource which was previously locked either manually or automatically by the system. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicUserRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(user);
var uri = params['model'].links('unlock').href;
```


**Example**:
```js
//  user is a resource previously fetched using get action.				 
baasicUserService.unlock(user)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicUserService.lock() 

Returns a promise that is resolved once the lock user action has been performed. This action will lock the user resource out of the system. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicUserRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(user);
var uri = params['model'].links('lock').href;
```


**Example**:
```js
// user is a resource previously fetched using get action.				 
baasicUserService.lock(user)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicUserService.approve() 

Returns a promise that is resolved once the approve user action has been performed. This action will mark the user resource as 'approved' in the system. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicUserRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(user);
var uri = params['model'].links('approve').href;
```


**Example**:
```js
// user is a resource previously fetched using get action.				 
baasicUserService.lock(user)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicUserService.disapprove() 

Returns a promise that is resolved once the disapprove user action has been performed. This action will mark the user resource as 'not approved' in the system. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicUserRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(user);
var uri = params['model'].links('disapprove').href;
```


**Example**:
```js
// user is a resource previously fetched using get action.				 
baasicUserService.lock(user)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicUserService.changePassword() 

Returns a promise that is resolved once the changePassword action has been performed. This action will update user's password selection.


**Example**:
```js
baasicUserService.changePassword('<username>', {
  newPassword : '<new-password>',
  sendMailNotification : false
})
.success(function () {
  // perform success action here
})
.error(function (data, status, headers, config) {
  // perform error handling here
})
.finally (function () {});
```


### baasicUserService.routeService() 

Provides direct access to `baasicUserRouteService`.


**Example**:
```js
baasicUserService.routeService.get.expand(expandObject);
```


### baasicUserService.socialLogin.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns a list user resource connected social login providers.


**Example**:
```js
baasicUserService.socialLogin.get('<username>')
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicUserService.socialLogin.remove() 

Returns a promise that is resolved once the remove action has been performed. This action removes the user resource social login connection from the specified provider.


**Example**:
```js
baasicUserService.socialLogin.remove('<username>', '<provider>')
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```



* * *

**Notes:**
 - Refer to the [Baasic REST API](http://dev.baasic.com/api/reference/home) for detailed information about available Baasic REST API end-points.
 - All end-point objects are transformed by the associated route service.







