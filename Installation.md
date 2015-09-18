# Installation

The gaurav-angular-indexeddb is a wrapper for using indexeddb in angular. You can create your database schema create simple or complex search operations using model's of table provided by it.

## Installation

### Adding to application dependency
Simply add add the **indexddb.js** file to your application.
Then add indexed-db to your angular module dependencies like this

````javascript
angular.module('demo',['indexed-db']);
````

## Adding to controller

````javascript
angular.module('demo').controller('testController', function($scope, indexeddb){
...
});

````
