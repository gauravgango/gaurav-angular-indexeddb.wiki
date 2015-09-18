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
Suppose we already have data inside users table for example the add fired on users model.

To add with relation do the following
*Create an object with its property names as tables names where address will be attached
*Further the the property will again be an object containing field property indicating index
````javascript
   angular.module('demo').controller('testController', function($scope, indexeddb){
     $scope.test = 'No record';

     indexeddb.then(function (db) {
          var address = {
               address1 : 'address1',
          }
    
         var relation = {
              users : { //the name of the table where address will be attached as property name
                    field : 'addresses', //index of the users table where address will be stored
              }
         }

          db.models.users.withRelations(relation).add(address).then(function(record){
                $scope.test = record; //note your scope will be automatically updated.
          });
     });
````

**Note** The record instance in this case will be also consists a *Relations* property containing all the affected users record where the current address was attached

You can also set multiple tables for relation to be added like users table and contacts table.
````javascript
 var relation = {
    users : {
       field : 'addresses'
    },
    contacts : {
       field : 'contactAddresses'
    }
 }
````

## Passing filter to the Add with relation
 You can also pass a secondary property by the name **filter** along with field. The filter property will be a function which will receive the current record value to be joined, in this case with users you will get each record value to be compared against. You must return true or false. 

The filters result passing true will will be used add relation other any other result will simply be ignored.

For example you only want to add it against user where **_id** is **3** or **isSingle** is **false**,

````javascript
   angular.module('demo').controller('testController', function($scope, indexeddb){
     $scope.test = 'No record';

     indexeddb.then(function (db) {
          var address = {
               address1 : 'address1',
          }
    
         var relation = {
              users : { //the name of the table where address will be attached as property name
                    field : 'addresses', //index of the users table where address will be stored,
                    filter : function (userRecord){
                         return (userRecord._id === 3 || userRecord.isSingle === true);
                    }
              }
         }

          db.models.users.withRelations(relation).add(address).then(function(record){
                $scope.test = record; //note your scope will be automatically updated.
          });
     });
````

##Adding data with many to many relationship
Similarly you can have many to many relationship where both the sides will contain links.
For example the users table and address table. We already know how to attach address to a user but what if we want to attach users to address as well.

In order to achieve this the address table will have an index by the name **users** as multiEntry and will also be an array type.

Our relation object will also contain a property many which again will be an object containing two more properties **field** and **isMany**. The **field** property will indicate index in address table and **isMany** flag will be set to true.

````javascript
    var relation = {
       users : { //the name of the table where address will be attached as property name
           field : 'addresses', //index of the users table where address will be stored,
           filter : function (userRecord){
                return (userRecord._id === 3 || userRecord.isSingle === true);
           },
           many {
             field : 'users' //index in address table
             isMany : true
           }
       }
    }

    db.models.users.withRelations(relation).add(address).then(function(record){
                $scope.test = record; //note your scope will be automatically updated.
          });
````