Data rapresentation can be customized by integrating auto casting to [Eloqent API Resource](https://laravel.com/docs/master/eloquent-resources).
After defining your JsonResource class you can specify it either by setting the protected `$useResource` field 
```php
class TestQuerableResource extends \Plokko\QuerableResource\QuerableResource {
  protected $useResource = YourJsonResourceClass::class;
  protected function getQuery(): Illuminate\Database\Eloquent\Builder
  {
	  return App\User::where('id','>',0); // Just a simple query to demonstrate functionality
  }
}
```
or by calling `useResource` method
```php
$qr->useResource(YourJsonResourceClass::class);
```