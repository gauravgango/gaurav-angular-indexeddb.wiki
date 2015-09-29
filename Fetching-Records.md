# Query Building
 The query building is done at a single index at a time for searching.

##Using the keyPath for searching

By default if you do not specify any kind of index it will search in default keyPath.

##The find()
The find selects and retrieves the first record found in and returns. If no record is found it will return undefined.

Searching directly on keyPath with find
````javascript
  indexeddb.then(function(db){

       //the result will be first record searched on keyPath '_id' in users table which will be 1
       db.models.users.find().then(function(record){
            $scope.test = record;  //the scope will be updated automatically;
       });
  });
````

##Retrieving all records in table getAll()
In order to retrieve all records in the table use **getAll** function. 
The result will be an array of objects which are the records.

````javascript
  indexeddb.then(function(db){

       //the result searched on keyPath '_id' in users table till the end of records
       db.models.users.getAll().then(function(records){
            $scope.test = records;  //the scope will be updated automatically;
       });
  });
````

##Using index for search select(_(string)indexName_)
If you would like to search using a index rather than keyPath use **select(_indexName_)** along with find or getAll functions.


Let first value at email be **test@test.com**
````javascript
  indexeddb.then(function(db){

       //the result searched on index 'email' in users table and will return test@test.com
       db.models.users.select('email').find().then(function(record){
            $scope.test = record;  //the scope will be updated automatically;
       });

       //the result searched on index 'email' in users table and will fetch all records
       db.models.users.select('email').getAll().then(function(records){
            $scope.test = records;  //the scope will be updated automatically;
       });
  });
````

##Searching for equal values equal(_(mixed)value_)
For firing queries like email = 'test5@test.com' you can use the equal selector. And once you are set either fire find for searching first record or getAll to search for all records

````javascript
  indexeddb.then(function(db){

       //the result searched on index 'email' in users table and will return test5@test.com if exists else undefined
       db.models.users.select('email').equal('test5@test.com').find().then(function(record){
            $scope.test = record;  //the scope will be updated automatically;
       });

       //the result searched on index 'email' in users table and will fetch all records matching explicitly the values 
       db.models.users.select('email').equal('test@test.com').getAll().then(function(records){
            $scope.test = records;  //the scope will be updated automatically;
       });
  });
````

##Less than values lt(_(mixed)value_)

You can fire a less than selector using **lt** function on keyPath or on any of the indexes. Just add lt after the models._tableName_. This will not include the value passed as parameter

````javascript
  indexeddb.then(function(db){

       //the result searched on index 'email' in users table and will return test@test.co       db.models.users.select('email').lt('test10@test.com').find().then(function(record){
            $scope.test = record;  //the scope will be updated automatically;
       });

       //the result searched on index 'email' in users table and will fetch all records less than test5@test.com
       db.models.users.select('email').lt('test10@test.com').getAll().then(function(records){
            $scope.test = records;  //the scope will be updated automatically;
       });
  });
````

##Less than and equal function lte(_(mixed)value_)
Similarly you can fire lte function but this function will contain the value passed for referencing.

````javascirpt
       db.models.users.select('email').lte('test5@test.com').getAll().then(function(records){
            $scope.test = records;  //the scope will be updated automatically;
       });
  });
````

##Greater than function gt(_(mixed)value_)
Similarly you can fire get function bringing values greater than the reference value passed but this function will not contain the value passed for referencing.

````javascirpt
       db.models.users.select('email').gt('test5@test.com').getAll().then(function(records){
            $scope.test = records;  //the scope will be updated automatically;
       });
  });
````

##Greater than and equal function gte(_(mixed)value_)
Similarly you can fire get function bringing values greater than the reference value passed but this function will contain the value passed for referencing.

````javascirpt
       db.models.users.select('email').gte('test5@test.com').getAll().then(function(records){
            $scope.test = records;  //the scope will be updated automatically;
       });
  });
````

##Between function between(_(mixed)lowerValue_, _(mixed)upperValue_)
The between function will retrieve any values between the bound values.

````javascirpt
        db.models.users.select('email').between('test@test.com','test5@test.com').getAll().then(function(records){
            $scope.test = records;  //the scope will be updated automatically;
       });
  });
````

##Setting as case insensitive setCaseInsensitive(boolean)
The indexeddb by default searches as case sensitive operation throughout the default api but you can override this by using the setCaseInsensitive and pass true for searching for case insensitive searches on indexes.

**Note** has no impact if any of the value passed is not string type.


````javascirpt
        db.models.users.select('email').between('test@test.com','test5@test.com').setCaseInsensitive(true).getAll().then(function(records){
            $scope.test = records;  //the scope will be updated automatically;
       });
  });
````

##Order by orderDesc(boolean)
By default all records fetched are in ascending order.
You can specify descending order of data by setting 'orderDesc' to true which will sort records in descending order.

````javascript
 db.models.users.orderDesc(true).getAll().then(function(records){
         $scope.users = records; //fetched data in descending order
 });
```` 
