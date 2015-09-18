#Deleting Records

##Default delete delete(_(keyPathValue+integer)value_)
The default delete is a wrapper around the indexeddb delete function which fires delete on a keyPath value.

Just pass the keyPath value of the record you want to delete.

````
  db.models.users.delete(2).then(function(){
    console.log('delete successfull');
  });
````

##Deleting with query builder destroy()
First create query using the query builder and then fire the **destroy** function to delete records. This function can be used on indexes as well unlike the default delete 

````javascript
   db.models.select('email').equal('test@test.com').then(function(){
      console.log('all records where email was test@test.com have been deleted');
   });
````


##Deleting with affecting relationships to other tables withRelations(_(object)value)
By default the relationship among other tables are with the table being operated upon are not affected thus you can use the **withRelations** to detach the record form them.

Create an relations object containing the name of tables as properties and these properties will be again an object type containing property field which will indicate the index containing the values of relation

For example users table containing the addresses index for table address

````javascript
   var relations {
       users : {
           field : 'addresses'
       }
   };

   db.models.equal(3).withRelations(relations).then(function(){
      console.log('all records where address _id was 3 have been deleted and all users record where the current record was attached has been updated');
   });
````

**Note** All users table records timeStamps will be updated as well if set.

