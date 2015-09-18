#Adding data
In your controller after you got the **db** instance you will be able to use the inbuilt query builder to add, update , fetch or delete in indexeddb.

## Adding a single record to table
When we have a **db** instance you can call **db.models** followed by your table/objectStore name and fire the add function. In the add function you can pass the data you want to save and the function will run asynchronously and provide an **then** with newly created record with keyPath value as well.

If you have set timeStamps it will also provide timeStamps value

````javascript
 angular.module('demo').controller('testController', function($scope, indexeddb){
     $scope.test = 'No record';

     indexeddb.then(function (db) {
          var user = {
               email : 'test@test.com',
               name : {
                 firstName : 'test'
               }
          }
          db.models.users.add(user).then(function(record){
                $scope.test = record; //note your scope will be automatically updated.
          });
     });
});
````

## Adding multiple records
You can also add multiple records at once using the **addMultiple** function.
The result will return an array of objects with keyPath values as well as timeStamps if set.

For example
````javascript
 angular.module('demo').controller('testController', function($scope, indexeddb){
     $scope.test = 'No record';

     indexeddb.then(function (db) {
          var users = [{
               email : 'test@test.com',
               name : {
                 firstName : 'test'
               }
            },{
               email : 'test1@test.com',
               name : {
                 firstName : 'test1',
                 middleName : 'middleTest1'
               },
               isSingle : false,
            },{
               email : 'test2@test.com',
               isSingle : false,
            }]
          db.models.users.addMultiple(users).then(function(records){
                $scope.test = records; //note your scope will be automatically updated.
          });
     });
});
````

##Adding data with many to one relationship
Say you would like to maintain a many to one relationship with an table/objectStore **address** whose keyPath id is stored in **users** table in an index **addresses** automatically without needing to go through entire users table and adding manually.
This can be a be achieved using the **withRelations** along with **add** function

**Note:** Inorder to achieve this there must be an index named addresses in users table with mutiEntry set. The addresses index will be an array only containing keyPath value of address table

*The users table schema
````javascript
name : 'users'
timeStamps : true
fields : [{
   name : '_id',
   keyPath : true
},{
   name : 'email',
   unique : true
},{
   name : 'addresses',
   multiEntry : true
}]
````

* The address table
````javascript
name : 'users'
timeStamps : true
fields : [{
   name : '_id',
   keyPath : true
},{
   name : 'address1',
}]
````
Suppose we already have data inside users table for example the add fired on users model

To add with relation do the following
````javascript
   angular.module('demo').controller('testController', function($scope, indexeddb){
     $scope.test = 'No record';

     indexeddb.then(function (db) {
          var address = {
               email : 'test@test.com',
               name : {
                 firstName : 'test'
               }
          }
          db.models.users.add(user).then(function(record){
                $scope.test = record; //note your scope will be automatically updated.
          });
     });
````