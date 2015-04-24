The Rest_Resource is an abstract class which the user should extend. The Rest_Resource class provides basics for handling the four main request methods: `POST`, `GET`, `PUT`, `DELETE`.

# Variables
* [request](#user-content-request)

# Methods
* [resource_post](#user-content-resource_post)
* [resource_get](#user-content-resource_get)
* [resource_put](#user-content-resource_put)
* [resource_delete](#user-content-resource_delete)

## request

The current [Rest_Request](https://github.com/ddmills/lightweight-rest/wiki/Rest_Request-Reference) object. This same object is also passed in to each resource_* method.

#### Signature
`protected Rest_Request $request;`

##### Example 1
```php
$this->request->method; // returns 'GET', 'POST', 'DELETE', etc.
$this->request->inputs; // returns a Rest_Inputs object
```

***

## resource_post

The method that handles the request when this Resource is requested with POST. By default this method throws a "405, The POST request is not available for this resource". This method should be overwritten to process the request. POST is usually reserved for "creating" a new resource instance.

##### Signature
```php 
public mixed resource_post(Rest_Request $request);
```

##### Parameters
1. $request: Rest_Request. The current [Rest_Request](https://github.com/ddmills/lightweight-rest/wiki/Rest_Request-Reference) object. This is the same as the protected [$request](#user-content-request) variable.

#### Returns
1. mixed. Any content that you want to be returned in the response. This could be void, null, false, an array, or anything that can be converted to JSON.

##### Example 1

If we have the mapping:
```php
$api->map('person/', 'PersonCollection_Resource.php');
```
The PersonCollection_Resource extends Rest_Resource and has an overwritten the `resource_post()` function.

Then when a POST request to `www.example.com/api/person` is made, with the POST variables "name=George&age=25"

```php
public function resource_post($request) {
    $name = $request->inputs->requires('name'); // "George"
    $age  = $request->inputs->requires('age');  // "25"
    
    // insert some information in the database,
    // generate an ID for it
    $id = '2C5092A';
   
    // usually on a POST request, you want 
    // to return the newly created object.
    return array(
        'name' => $name, 
        'age'  => $age,
        'id'   => $id
    );
}
```

And the response body will be some JSON:
```json
{
    "name": "George",
    "age": 25,
    "id": "2C5092A"
}
```

***

## resource_get

The method that handles the request when this Resource is requested with GET. By default this method throws a "405, The GET request is not available for this resource". This method should be overwritten to process the request. GET is usually reserved for "retrieving" a resource with a given URI parameter id.

##### Signature
```php 
public mixed resource_get(Rest_Request $request);
```

##### Parameters
1. $request: Rest_Request. The current [Rest_Request](https://github.com/ddmills/lightweight-rest/wiki/Rest_Request-Reference) object. This is the same as the protected [$request](#user-content-request) variable.

#### Returns
1. mixed. Any content that you want to be returned in the response. This could be void, null, false, an array, or anything that can be converted to JSON. For a GET request, you should return some data, or throw an error.

##### Example 1

If we have the mapping:
```php
$api->map('person/{num:person_id}/', 'Person_Resource.php');
```
The Person_Resource extends Rest_Resource and has an overwritten the `resource_post()` function.

Then when a GET request to `www.example.com/api/person/2C5092A` is made, and we have the follow get function:

```php
public function resource_get($request) {
    $id= $request->inputs->requires('person_id'); // "2C5092A"

    // retrieve some information in the database
    // based on the id
    $person = array(
        'name' => 'George', 
        'age'  => 25,
        'id'   => '2C5092A'
    );

    // return the person object that was requested
    if ($person) return $person;

    // if person couldn't be found, we can throw an exception
    throw new Exception('Person with given ID not found.', 404);
);
```

And the response body will be some JSON:
```json
{
    "name": "George",
    "age": 25,
    "id": "2C5092A"
}
```

**Note**, if the ID did not exist, it would return the following JSON:
```json
{
    "error": "Person with given ID not found."
}
```

***

## resource_put

The method that handles the request when this Resource is requested with PUT. By default this method throws a "405, The PUT request is not available for this resource". This method should be overwritten to process the request. PUT is usually reserved for "updating" an existing resource instance.

##### Signature
```php 
public mixed resource_put(Rest_Request $request);
```

##### Parameters
1. $request: Rest_Request. The current [Rest_Request](https://github.com/ddmills/lightweight-rest/wiki/Rest_Request-Reference) object. This is the same as the protected [$request](#user-content-request) variable.

#### Returns
1. mixed. Any content that you want to be returned in the response. This could be void, null, false, an array, or anything that can be converted to JSON.

##### Example 1

If we have the mapping:
```php
$api->map('person/{num:person_id}/', 'Person_Resource.php');
```
The Person_Resource extends Rest_Resource and has an overwritten the `resource_put()` function.

Then when a PUT request to `www.example.com/api/person/2C5092A` is made, with the request body variables "name=Jenny&age=26"

```php
public function resource_put($request) {
    $name = $request->inputs->requires('name'); // "Jenny"
    $age  = $request->inputs->requires('age');  // 26
    $id   = $request->inputs->requires('person_id');   // "2C5092A";

    // update some information in the database

    // usually on a PUT request, you want 
    // to return the newly updated object.
    return array(
        'name' => $name, 
        'age'  => $age,
        'id'   => $id
    );
}
```

And the response body will be some JSON:
```json
{
    "name": "Jenny",
    "age": 26,
    "id": "2C5092A"
}
```

***

## resource_delete

The method that handles the request when this Resource is requested with DELETE. By default this method throws a "405, The DELETE request is not available for this resource". This method should be overwritten to process the request. DELETE is usually reserved for "deleting" an existing resource instance.

##### Signature
```php 
public mixed resource_delete(Rest_Request $request);
```

##### Parameters
1. $request: Rest_Request. The current [Rest_Request](https://github.com/ddmills/lightweight-rest/wiki/Rest_Request-Reference) object. This is the same as the protected [$request](#user-content-request) variable.

#### Returns
1. mixed. Any content that you want to be returned in the response. This could be void, null, false, an array, or anything that can be converted to JSON. Usually you want to return true if the object was successfully deleted, or throw an error if the object did not exist.

##### Example 1

If we have the mapping:
```php
$api->map('person/{num:person_id}/', 'Person_Resource.php');
```
The Person_Resource extends Rest_Resource and has an overwritten the `resource_delete()` function.

Then when a DELETE request to `www.example.com/api/person/2C5092A` is made:

```php
public function resource_delete($request) {
    $id = $request->inputs->requires('person_id');   // "2C5092A";

    // remove some information in the database
    // and check that it was indeed removed
    $deleted = true;

    // usually on a DELETE request, you want 
    // to return true of the object was deleted
    if ($deleted) return true;

    throw new Exception('The person with given ID was not found.', 404);
}
```

And the response body will be some JSON:
```json
true
```