# Query Building On Other Fields

## The 'whereOther' builder
The 'whereOther' allows to created query building on non indexed values as well as indexed values when already searching on indexed values.

### And function whereOtherAnd(_(string)_ propertyName, _(mixed)_ value)
The 'whereOtherAnd' allows to search using 'and' logic on the result being fetched to other field values not in indexed 

````javascript
  /*
    data set being searched on users
   {
     _id : 1, KeyPath
     email : 'test@test.com' //indexed property
     name : {
          firstName : 'testFirstName', //indexed property
          middleName : 'testMiddleName',
          lastName : 'testLastName', //indexed property
       },
     gender : 'Male'
     addresses : [1,2,3]
   }

   {
     _id : 2, KeyPath
     email : 'test@test1.com' //indexed property
     name : {
          firstName : 'test1FirstName', //indexed property
          middleName : 'testMiddleName',
          lastName : 'test1LastName', //indexed property
       },
     gender : 'Male'
     addresses : [3]
   }

    {
     _id : 3, KeyPath
     email : 'test@test3.com' //indexed property
     name : {
          firstName : 'test1FirstName', //indexed property
          lastName : 'test2LastName', //indexed property
       },
     gender : 'Fe-male'
     addresses : [3, 5, 1]
   }
   
  */

  //searching for users where gender = male and firstName = test1FirstName

  db.models.users.select('firstName').equal('test1FirstName').whereOtherAnd('gender', 'Male').getAll().then(function(records){
      $scope.users = records //will return only one record 
  });
````


### And function whereOtherOr(_(string)_ propertyName, _(mixed)_ value)
The 'whereOtherOr' allows to search using 'or' logic on the result being fetched to other field values not in indexed.

````javascript

  //seraching for same even if gender is female

  db.models.users.select('firstName').equal('test1FirstName').whereOtherAnd('gender', 'Male').whereOtherOr('gender','Fe-male).getAll().then(function(records){
      $scope.users = records //will return two record 
  });
````

### Nesting query 

You can further keep adding 'whereOther' function by nesting then
````javascript
     db.models.users.select('firstName').equal('test1FirstName').whereOtherAnd('gender', 'Male').whereOtherOr('gender','Fe-male).whereOtherAnd('_id', 3).getAll().then(function(records){
      $scope.users = records 
  });
````

### Where In whereOtherIn((string) propertyName, (array) value)

Similarly you can use the the 'whereIn' for non indexed fields using 'whereOtherIn' by passing an array value to filter. 

````javascript
     db.models.users.select('firstName').equal('test1FirstName').whereOtherAnd('gender', 'Male').whereOtherOr('gender','Fe-male).whereOtherIn('_id', [3,2]).getAll().then(function(records){
      $scope.users = records 
  });
````


### Where In whereOtherNotIn((string) propertyName, (array) value)

Similarly you can use the the 'whereNotIn' for non indexed fields using 'whereOtherNotIn' by passing an array value to filter. 

````javascript
     db.models.users.select('firstName').equal('test1FirstName').whereOtherAnd('gender', 'Male').whereOtherOr('gender','Fe-male).whereOtherNotIn('_id', [1]).getAll().then(function(records){
      $scope.users = records 
  });
````