If you want to customize the data representation you can specify an [Eloqent API Resource](https://laravel.com/docs/master/eloquent-resources) in the protected field *$useResource*:

```php
class TestQuerableResource extends \Plokko\QuerableResource\QuerableResource {
  protected
   $useResource = \App\Http\Resources\UserResource::class;
  protected function getQuery(): Illuminate\Database\Eloquent\Builder
  {
	  return App\User::where('id','>',1); // Just a simple query to demonstrate functionality
  }
}
```