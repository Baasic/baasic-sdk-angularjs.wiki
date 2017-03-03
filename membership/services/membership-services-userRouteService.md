# baasicUserRouteService

Baasic User Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic User Route Service to obtain needed routes while other routes will be obtained through HAL. By convention, all route services use the same function names as their corresponding services.



* * *

### baasicUserRouteService.exists() 

Parses user exists route; URI template should be expanded with the username whose availability you'd like to check.


**Example**:
```js
baasicUserRouteService.exists.expand(
	{username: '<username>'}
);               
```


### baasicUserRouteService.find() 

Parses find user route which can be expanded with additional options. Supported items are: - `searchQuery` - A string referencing user properties using the phrase or BQL (Baasic Query Language) search.- `page` - A value used to set the page number, i.e. to retrieve certain user subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the user property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicUserRouteService.find.expand(
	{searchQuery: '<search-phrase>'}
);               
```


### baasicUserRouteService.get() 

Parses get user route which must be expanded with the username of the previously created user resource in the system. Additional expand supported items are:- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicUserRouteService.get.expand(
	{username: '<username>'}
);               
```


### baasicUserRouteService.create() 

Parses create user route, this URI template does not expose any additional options.


**Example**:
```js
baasicUserRouteService.create.expand({});              
```


### baasicUserRouteService.changePassword() 

Parses change password route, URI template should be expanded with the username of the user resource whose password should be updated.


**Example**:
```js
baasicUserRouteService.changePassword.expand(
	{username: '<username>'}
);              
```


### baasicUserRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicUserRouteService.parse(
	'<route>/{?embed,fields,options}'
).expand(
	{embed: '<embedded-resource>'}
);
```


### baasicUserRouteService.socialLogin.get() 

Parses get social login route, URI template should be expanded with the username of the user resource whose social login connections should be retrieved.


**Example**:
```js
baasicUserRouteService.socialLogin.get.expand({
  username : '<username>'
});            
```


### baasicUserRouteService.socialLogin.remove() 

Parses remove social login route which can be expanded with additional items. Supported items are:- `username` - A username which uniquely identifies an application user whose social login connection needs to be removed.- `provider` - Provider from which to disconnect the login resource from.


**Example**:
```js
baasicUserRouteService.socialLogin.remove.expand({
  username : '<username>',
  provider : '<provider>'
});          
```



* * *

**Notes:**
 - Refer to the [Baasic REST API](http://dev.baasic.com/api/reference/home) for detailed information about available Baasic REST API end-points.
 - [URI Template](https://github.com/Baasic/uritemplate-js) syntax enables expanding the Baasic route templates to Baasic REST URIs providing it with an object that contains URI parameters.
 - All end-point objects are transformed by the associated route service.







