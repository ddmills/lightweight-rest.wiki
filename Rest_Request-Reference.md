The Rest_Request class encapsulates a single request. This object will be created manually when [Rest_Api:process()](https://github.com/ddmills/lightweight-rest/wiki/Rest_Api-Reference#user-content-process) is called. A Rest_Request object is provided to all [Rest_Resource](https://github.com/ddmills/lightweight-rest/wiki/Rest_Resource-Reference) methods.

# Public Variables
* [method](#user-content-method)
* [endpoint](#user-content-endpoint)
* [inputs](#user-content-inputs)

## method

The http request method that was used, initially it is based on `$_SERVER['REQUEST_METHOD']` and `$_SERVER['HTTP_X_HTTP_METHOD']` methods. If `$_SERVER['HTTP_X_HTTP_METHOD']` is not `DELETE` or `PUT`, an error "405, Unexpected Header" is thrown.

#### Signature
`public String $method;`

##### Example 1
```php
$request->method; // returns 'GET', 'POST', 'DELETE', etc.
```

***

## endpoint

This array contains all sections of the URL that was requested, separated by `/`. This variable is usually unnecessary to process. However, you might want to log or save this data if trying to do rate limiting.

#### Signature
`public Array<String> $endpoint;`

##### Example 1

When a request is made to the url: `www.example.com/api/some/collection/55?addition=hello`

```php
print_r ($request->endpoint); // prints array(`some`, `collection`, `55`);
```

***

## inputs

This provides access to a [Rest_Inputs](https://github.com/ddmills/lightweight-rest/wiki/Rest_Inputs-Reference) variable which describes all of the inputs for the current request.

#### Signature
`public Rest_Inputs $inputs;`

##### Example 1

If the mapping has form: `some/collection/{num:collection_id}/`, and a request is made to the url: `www.example.com/api/some/collection/55?addition=hello`

```php
echo $request->inputs->get('collection_id'); // echos 55;
echo $request->inputs->get('addition');      // echos "hello";
```