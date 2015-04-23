The Rest_Inputs class holds all inputs from the current request. This includes `GET` query variables, `POST` variables, `PUT` variables, and URI variables.

# Methods
* [get](#user-content-get)
* [uri](#user-content-uri)
* [body](#user-content-body)
* [query](#user-content-query)
* [requires](#user-content-requires)

## get

Get an input variable. Note that the input variable can be a query variable, a POST variable, or part of the URI.

##### Signature
```php 
public mixed get($key);
```
##### Parameters
1. $key: string. The key

#### Returns
1. mixed or void. If the key/value pair exist, it will return the value. If not, it will return void.

##### Example 1
If there is a mapping: `www.example.com/api/{num:user_id}/

And a request was made to: `www.example.com/api/78?updateProfile="true"`

```php
$id = $inputs->get('user_id'); // 78 (a "uri" variable)
$update = $inputs->get('updateProfile') // true (a "query" variable)
```

***

## uri

Get an input variable from the URI.

##### Signature
```php 
public mixed uri($key);
```
##### Parameters
1. $key: string. The key

#### Returns
1. mixed or void. If the key/value pair exist, it will return the value. If not, it will return void.

##### Example 1
If there is a mapping: `www.example.com/api/{num:user_id}/

And a request was made to: `www.example.com/api/78`

```php
$id = $inputs->uri('user_id'); // 78 (a "uri" variable)
```

***

## body

Get an input variable from the request body (such as POST, or PUT). These are retrieved via `file_get_contents('php://input')`, and POST vars.

##### Signature
```php 
public mixed body($key);
```
##### Parameters
1. $key: string. The key

#### Returns
1. mixed or void. If the key/value pair exist, it will return the value. If not, it will return void.

##### Example 1
If there is a mapping: `www.example.com/api/{num:user_id}/

And a request was made to: `www.example.com/api/78` with a POST variable `"name"="George"`

```php
$name = $inputs->body('name'); // "George" (a "body" variable)
```

***

## query

Get an input variable from the request query string.

##### Signature
```php 
public mixed query($key);
```
##### Parameters
1. $key: string. The key

#### Returns
1. mixed or void. If the key/value pair exist, it will return the value. If not, it will return void.

##### Example 1
If there is a mapping: `www.example.com/api/{num:user_id}/

And a request was made to: `www.example.com/api/78?some_var=helloworld&other=false`
```php
$some = $inputs->query('some_var'); // "helloworld" (a "query" variable)
$other = $inputs->query('other'); // false (a "query" variable)
```

***

## requires

Require an input to be provided. If it is provided, the input is returned. If it is not provided, an error is thrown which will tell the user that a variable with given key must be provided.

##### Signature
```php 
public mixed requires($key, $type=null);
```
##### Parameters
1. $key: string. The key
1. $type: string. One of 'uri', 'body', 'query', or null. The place where the `$key` must be present.

#### Returns
1. mixed. If the key/value pair exist, it will return the value. If not, it throw an error.

##### Example 1
Require the variable "name" to be present somewhere in the request.

```php
$name = $inputs->require('name');
```

If `name` is not present, the Exception: `'Input "name" missing'` will be thrown, resulting in a 400 response with the given exception text.

##### Example 2
Require the variable "name" to be present somewhere in the request body.

```php
$name = $inputs->require('name', 'body');
```

If `name` is not present, the Exception: `'Input "name" missing'` will be thrown, resulting in a 400 response with the given exception text.