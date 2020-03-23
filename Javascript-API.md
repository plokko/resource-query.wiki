The package does include a Javascript counterpart to help query the back-end; 
the package is distributed with the composer package instead of a separate npm package as it's strictly related to the php implementation.


Include it in `resources/js/app.js`
```js
import ResourceQuery from "../../vendors/plokko/resource-query/js/ResourceQuery";
// Make it available in pages
window.ResourceQuery = ResourceQuery;
//...
```