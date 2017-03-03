# baasicUserSkillRouteService

Baasic User Skill Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic User Skill Route Service to obtain needed routes while other routes will be obtained through HAL. By convention, all route services use the same function names as their corresponding services.



* * *

### baasicUserSkillRouteService.find() 

Parses find route which can be expanded with additional options. Supported items are: - `searchQuery` - A string referencing user skill properties using the phrase or BQL (Baasic Query Language) search.- `page` - A value used to set the page number, i.e. to retrieve certain user skill subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the user skill property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicUserSkillRouteService.find.expand({searchQuery: '<search-phrase>'});               
```


### baasicUserSkillRouteService.create() 

Parses create route; this URI template does not expose any additional options.


**Example**:
```js
baasicUserSkillRouteService.create.expand({});              
```


### baasicUserSkillRouteService.get() 

Parses get route; this route doesn't expose any properties.


**Example**:
```js
baasicUserSkillRouteService.get.expand({});               
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https://github.com/Baasic/baasic-rest-api/wiki) for detailed information about available Baasic REST API end-points.
 - [URI Template](https://github.com/Baasic/uritemplate-js) syntax enables expanding the Baasic route templates to Baasic REST URIs providing it with an object that contains URI parameters.
 - All end-point objects are transformed by the associated route service.







