This package allows the definition of filters applicable to the base query by the user.

## Defining filters

Filters can be defined in the *init* method of the class
```php
class ExampleQuerableResource extends ResourceQuery {

    protected function getQuery(): \Illuminate\Database\Eloquent\Builder
    {
        return User::where('id','>',0); // Just a simple query to demonstrate functionality
    }

    protected function init()
    {
        $this
            ->filter('name','like%')
            ->filter('email','%like%');
        //...
    }

}
```
or after its initialization

```php
$qr = new ExampleQuerableResource();
$qr->filter('name','like%')
   ->filter('email','%like%');
//...
```
```php
$query = User::select(['id','name','email'])->where('id','>',0);
$qr =  new ResourceQueryBuilder($query);
$qr->filter('name','like%')
   ->filter('email','%like%');
```
The *init* function will be called after the class constructor so any additional filters will be applied after.

## Adding filters
Filters are composed of a filter name (request query parameter associated with the filter), 
a condition used to parse the filters and a field name used to specify the table field to apply the filter to.

You can add filters with the **filter** function in the main *ResourceQuery* class (alias to filters->add function) or via the **add** or **set** function in the **filter** propriety.
The **add** method will add or edit an existing filter, the **set** method will overwrite every setting if the filter exists.

```php
$qr = new ExampleQuerableResource();
$qr->filter('filter-label','=','fieldA');
//alias of
$qr->filters->add('filter-label')->field('fieldA')->condition('=');
$qr->filters->set('filter-label2')->field('fieldB')->condition('%like%');
```

### Filter  conditions
The condition can be either a base SQL condition (like `=`,`!=`,`<>`,`like`,`in`, etc.), 
a shortand helper like `like%`,`%like` or `%like%` that will add a "%" character before, after or at both ends of the input
or a Callable function that will resolve the filter.

To the Callable filter will be passed 3 parameters:
 1. `\Illuminate\Database\Eloquent\Builder` $query - The query where to apply the filter
 2. `mixed` $value - The filtered value
 3. `FilterCondition` $condition - The current condition, used to retrive condition or field name, etc. 

```php
$qr->filters->add('label')
//->field('field') //<-- Field is optional for callback filters as you will write your own query
->condition(function($query,$value,FilterCondition $condition){
     $query->where('field1','like',$value)//Your custom query, just an example
           ->where('field2','like',$value);
   });
```
### Removing filters

You can remove a filter with 

```php 
$qr->filters->remove('<FILTER_NAME>');
```

or with unset function

```php
unset($qr->filters['<FILTER_NAME>']);
```

If you wish to remove all filters use
```php 
$qr->removeFilters();
```
or
```php
$qr->filters->removeAll();
```


### Filter query parameter
Filters are passed as query parameters, to avoid query parameter conflicts they can be encapsulated as a query array (ex. "url?filter[name]=value1&filter[email]=value2" ) by defining it with `setQueryParameter` on the FilterBuilder

```php
$qr->filters->setQueryParameter('filter');//<-- 'filter' will be used as the root query parameter 
```

By default `'filter'` will be used as a query parameter, if the query parameter is set to `null` the root query parameter will be used (ex.: "url?name=value1&email=value2")

### Additional filter rules

#### Default filter value
If you want to apply a default value if the field is not present you can use defaultValue function:

```php
$resource->filters->add('filter1','=','fieldA')->defaultValue('1234');//If filter "filter1" is not set it will be applied with value "123"
```

#### Value formatting
If you want to format the filter value (ex. escaping characters, capitalize, etc.) 
before the filter is applied you can add a callable function with the `formatValue` function.
The original filter value will be passed as a parameter and the return value will be used as the new filter value.

Example:
```php
$resource->filters->add('filter1','=','fieldA')->formatValue(function($value){ return trim($value); });
```

#### Apply only if another filter is present
If you want to apply a filter ONLY if one or more filters are present you can use `applyIfPresent` function
```php
$resource->filters->add('filter1','=','fieldA');
$resource->filters->add('filter2','like','fieldB');
// If fitler1 or filter2 are empty fitler3 will be ignored
$resource->filters->add('filter3','=','fieldC')->applyIfPresent('filter1','filter2');
```

#### Apply only if another filter is absent
If you want to apply a filter ONLY if one or more filters are absent you can use `applyIfNotPresent` function
```php
$resource->filters->add('filter1','=','fieldA');
$resource->filters->add('filter2','like','fieldB');
// If fitler1 or filter2 are not empty fitler3 will be ignored
$resource->filters->add('filter3','=','fieldC')->applyIfNotPresent('filter1','filter2');
```
### Alternative filter defining methods
This library allows many ways to access and define the fiters:
you can define condition and field directly on the add or set function
```php
$resource->filters->add(<FILTER_NAME:string>,[<CONDITION:string|callable>],[<FIELD_NAME:string>]);
$resource->filters->set(<FILTER_NAME:string>,[<CONDITION:string|callable>],[<FIELD_NAME:string>]);
```
Or call it as a parameter, array or function (it will work like the *add* method)
```php
// Called as a parameter
$qr->filters-><FILTER_NAME>;

// Accessed as an array
$qr->filters['<FILTER_NAME>'];
// Called as a function
$qr->filters-><FILTER_NAME>([<CONDITION:string|callable>],[<FIELD_NAME:string>]);
```

The *add* and *set* function can be called also on the condition allowing a fluent filter definition:

```php
$qr->filters
     ->add('name')->field('name')->condition('like')
     ->add('email')->field('email')->condition('like'); //the add funtion will add a new filter and set the definition on the new one.
```


