#Helper's for query builder

##The where in whereIn(_(array)value_)
The **whereIn** can be used along with default query builder to filter out the data even more. You can pass values which the the database will bring in the range you provided.

for example our _id in users table needs to bring 3,4 and 54

**Note** You can still add basic query which is recommended to provide optimum performence

````javascript
    db.models.users.whereIn([54,3,4]).lte(60).getAll().then(function(records){
        $scope.test = records;
    });
````

##The where not in whereNotIn(_(array)value_)
The **whereNotIn** can be used along with default query builder to filter out the data even more. You can pass values which the the database will bring in the range you provided.

for example our email in users table needs to bring  other than test@test.com and test5@test.com 

**Note** Only one of whereIn or whereNotIn will be used. Preference set to whereIn i.e. if you have set both only whereIn will be used to filter data out.

````javascript
    db.models.users.select('email').gte('test2.test@com').whereNotIn(['test@test.com','test5@test.com']).getAll().then(function(records){
        $scope.test = records;
    });
````

##The filter filter(_function_)
The **filter** can be used along with default query builder and  to filter out the data even more according to your function. You only have to return true to conditions which satisfy. 

You will get an instance each record being processed for comparision 

````javascript
    db.models.users.select('email').gte('test2.test@com').whereNotIn(['test@test.com','test5@test.com']).getAll().filter(function(userRecord){
     return(userRecord.name !== undefined); //returning records where name property is defined
    }).then(function(records){
        $scope.test = records;
    });
````


##With Relation function withRelations(_(object)value_)

You can bring related tables data along with records being fetched like **users** table has relationship with **address** tables using **addresses** index and a **info** tables using index **infos**.

You can simply create query builder for users table then add withRelations passing object containing relationship tables as property name which will further have an object indicating an field property of linking the two tables. For example.

The result of these relationships will be contained inside a property in each users record by the name **Relations** which will be an object type with its properties as relation table names containing array of records

````javascript
   var relations = {
       address : {
          field : 'addresses' //the field in users table linking address table
       },
       info : {
          field : 'infos' // the field in users table linking info table
       }
   }
  db.models.users.select('email').whereIn(['test@test.com','test2@test2.com']).withRelations(relations).getAll().then(function(records){
    $scope.test = records;
   });
````

##Like query like(_(string)_value)
The like query builder searches for data on index using the wild card like '%value%' i.e. it will search for any record whose index will contain the value in the record index.

````javascript
 db.models.users.select('email').like('.com').getAll().then(function(records){
  ...do something
 });
````
