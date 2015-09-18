In your application config function add **indexeddbProvider** like this for configuring your database 

````javascript
angular.module('demo').config(function(indexeddbProvider){
   ....
})
````

## Setting database name
After injecting provider to config you can set database name using **setDbName** function like this

````javascript
angular.module('demo').config(function(indexeddbProvider){
   indexeddbProvider.setDbName('test');
})
````

## Setting database version
After injecting provider to config you can set database version using **setDbVersion** function. To fire updating the version number to a newer value will automatically trigger **upgradeneeded** event and will insert any new indexes you wish to enter;

````javascript
angular.module('demo').config(function(indexeddbProvider){
   indexeddbProvider.setDbName('test');
   indexeddbProvider.setDbVersion(1);
})
````


## Setting table schema
After injecting provider to config you can set database table/objectStore using **setDbTables** function. The function will create indexes and keyPath values according to field structure/index configuration you have given.

For table structure

````javascript
angular.module('demo').config(function(indexeddbProvider){
   indexeddbProvider.setDbName('test');
   indexeddbProvider.setDbVersion(1);

   var tables = [{     //setting table structure
      name : 'users',
      fields : [
   ...

    indexeddbProvider.setDbTables(tables);
})
````

## Usage
In you controller/factory just add **indexeddb** in your dependencies and call an then function to get a complete instance of models. The **db** will contain model an instance of **indexedDB** wrapped around in angular irrespective of browser.

````javascript
   angular.module('demo').controller('testController', function($scope, indexeddb){
       indexeddb.then(function (db) {
           
        })

});
````