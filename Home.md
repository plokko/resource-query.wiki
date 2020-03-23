# QuerableResource
A Laravel class that helps querying(paging and filtering) and returning Eloquent resources from Ajax.

Supports Laravel 5.5 Resources.
## Installation
Install it throught composer `composer require plokko\querable-resource`

## Quick start
First of all you need to extend the `Plokko\QuerableResource\QuerableResource` class implementing the *getQuery* method that returns the base query:
```php
 class TestQuerableResource extends \Plokko\QuerableResource\QuerableResource {
 
      protected function getQuery(): Illuminate\Database\Eloquent\Builder
      {
          return App\User::where('id','>',1); // Just a simple query to demonstrate functionality
      }
  }

```
Next we're going to instantiate it and return it to the request
```php
Route::get('/test',function(){
    $qr = new TestQuerableResource();
    return $qr;
});
```
The page should return a basic resource with all the results