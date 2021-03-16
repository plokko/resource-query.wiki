To enable client data filtering you must define a set of filters that the user can access;
the user can only interact with defined filters so if none are specified the user won't be able to filter the query.

Each filter is composed of a **name** (the label that will be used by the client), a **condition** and a **field** used to specify the name of the field in the query.

The filter name must be unique, you can define multiple filters using the same table field but with different setting by using different field names.

The condition can be either a base SQL condition (like =,!=,<>,like,in, etc.), a shortand helper like *like%*, *%like* or *%like%* that will add a "%" character before, after or at both ends of the input or a Callable function that will resolve the filter.

The filter field must be accessible by the base query; if not specified the filter name will be used (do mind that the filter name may not be directly mapped to a valid query field, in that case the field must be explicitly specified).


## Defining filters