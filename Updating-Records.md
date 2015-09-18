#Updating Records

##Default put of indexeddb put(_(object)value_)
Using the default put method will update the existing record with data passed. If any of the property are missing then the put method will delete them.

If you do not provide the keyPath value along with the object then the put method will create a new record rather than updating existing.

Function  returns updated instance of record.

````javascript
   var updateData = {
       _id : 1
      email : 'test123@test.com'
   };
   db.models.users.put(updateData).then(function(record){
        $scope.updatedRecord = record;
   });
````


##Updating multiple records update(_(object)value_)
The update method opens cursor and updates the those records which pass conditions. You can pass various properties to be updated rather than the singe complete object.

There are no return in resolve

````javascript
   var updateData = { //will only update/add property name in each record
      name : {
          firstName : 'test1'
      }
   };   

db.models.users.select('email').whereIn(['test@test.com','test5@test.com']).update(updateData).then(function(){
      console.log('successfully updated records');
   });
````
