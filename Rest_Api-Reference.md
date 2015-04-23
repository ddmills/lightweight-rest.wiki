# Rest_Api Reference
The Rest_Api object defines all of the URL mappings and controls how the output should be formatted.

# Methods
* [__construct](#user-content-__construct)
* [set_resource_root](#user-content-set_resource_root)
* [format_output](#user-content-format_output)
* [cors_enabled](#user-content-cors_enabled)
* [pretty_print](#user-content-pretty_print)
* [process](#user-content-process)
* [map](#user-content-map)

## __construct
Constructor for a Rest_Api object with resources located in given relative folder.

##### Signature
```php 
public __construct($resource_root = '');
```
##### Parameters
1. $resource_root, string or null. The relative folder that contains the resources files.

##### Example
```php
$api = new Rest_Api('resources');
```

***

## set_resource_root

Set where the resource files are located.

##### Signature
```php 
public void set_resource_root($resource_root);
```
##### Parameters
1. $resource_root: string or null. The relative folder that contains the resources files.

#### Returns
1. void

##### Example 1
```php
$api->set_resource_root('resources');
```

***

## format_output

Tell the api to format or not format all output. Formatted output will contain additional variables to describe the request.

##### Signature
```php 
public boolean format_output($val = null);
```
##### Parameters
1. $val: boolean or null. If true, output will be formatted. If false, output will not be formatted. If null, the method will just return the current status.

##### Returns
1. boolean. True if currently set to formatted, false if currently set to not formatted.

##### Example 1

This example will format the output
```php
$api->format_output(true);
```

The response will now contain "status", "code", and "data" variables: 
```json
{
    "status":"success",
    "code":200,
    "data":
    {
       "DATA HERE"
    }
}
```

The "status" can either be "success" or "failure".


##### Example 2

This example will not format the output
```php
$api->format_output(false);
```

The response will just contain the data:
```json
"DATA HERE"
```

***

## cors_enabled

Set or check if Cross-Origin Resource Sharing (CORS) is enabled. [Read more about CORs](http://en.wikipedia.org/wiki/Cross-origin_resource_sharing)

##### Signature
```php 
public boolean cors_enabled($val = null);
```
##### Parameters
1. $val: boolean or null. If true, CORS will be enabled. If false, CORS will be disabled. If null, the method will just return the current status.

##### Returns
1. boolean. True if CORS is enabled, false if disabled.

##### Example 1
Check if CORs is enabled
```php
$enabled = $api->cors_enabled(); // returns true if CORS is enabled, false otherwise
```

##### Example 2
Disable CORS:
```php
$enabled = $api->cors_enabled(false); // returns false
```

***

## pretty_print

Set or check if pretty printing for output is enabled.

##### Signature
```php 
public boolean pretty_print($val = null);
```

##### Parameters
1. $val, boolean or null. If true, pretty print will be enabled. If false, pretty print will be disabled. If null, the method will just return the current status of pretty print.

##### Returns
1. boolean, true if pretty print is enabled, false if disabled.

##### Example 1
Check if pretty print is enabled
```php
$enabled = $api->pretty_print(); // returns true if pretty print is enabled, false otherwise
```

##### Example 2
Enable pretty print:
```php
$enabled = $api->pretty_print(true); // returns true
```

***

## process

Process the current request. This is called after the mapping has been created. This method should only be called once for every request.

##### Signature
```php 
public void process();
```

##### Returns
1. void

##### Example 1
Process the current request:
```php
$api->process();
```

***

## map

Maps given url to given resource.

##### Signature
```php 
public void map($url, $resource);
```

##### Parameters
1. $url: String. The URL "key" to map. This url can contain wild cards, such as `{num:my_var}` and `{str:my_var}`. The $url must always end with a backwards slash. The URL is relative to the api root.
2. $resource: String. the resource "value" to be mapped to. This is the name of a PHP file. The name is relative to the resource root defined when the api is created, or with the `set_resource_root` method. The target resource must be a PHP file with a class that extends the Rest_Resource class. Note that the classname must be the same as the file name.

##### Returns
1. void

##### Example 1
Map a couple resources
```php
$api->map('some/url/{num:some_identifier}/', 'My_Resource.php');
$api->map('some/url/{num:some_identifier}/other/{str:some_name}/', 'other/My_Other_Resource.php');
```