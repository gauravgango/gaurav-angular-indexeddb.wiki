#  Creating Table/ObjectStore Structure

## Basic
In creating database you have seen that **tables** variable was directly added to the **setDbTables** function. Here you will learn to create various types of tables structure by simply creating an array of objects.  

First create an array like
````javascript
 var tables = [
];
````

In the array **tables** keep adding objects. Each object will represent schema of an table/objectStore

## Naming Table/ObjectStore
 Say we are to create an table/objectStore with name **users**. We will create an object with property **name** as users

````javascript
   var tables = [{
       name : 'users'
   }];
````

This will simply create an object store/table with name **users**;

### Creating keyPath 
By default if you don't pass any thing else it will create an default object store/table with **keyPath** name **_id**, with default indexeddb properties

In order to create your own keyPath and name it, you need to add a property in your table object by the name **fields** which will be an array type like this

````javascript
   var tables = [{
       name : 'users',
       fields : [
       ];
   }];
````

Inside the fields array you will then need to create objects will either correspond to indexes or keyPath. For keyPath you need to create an object of following format

````javascript
   var tables = [{
       name : 'users',
       fields : [{
           name : '_id', //setting the name of keyPath
           keyPath : true //setting this field as keyPath
       }];
   }];
````

Just give the **name** property indicating the name of keyPath and set property **keyPath** to true.
The keyPath fields will have auto increment setup.

**Note* Only one keyPath is allowed per table//objectStore. If you try to add more than one then you will get an error.

## Creating Indexes
In order to create index, simply add another object to fields array with name property. For example if we were to create an email index then we have to add it like this

````javascript
   var tables = [{
       name : 'users',
       fields : [{
           name : '_id',
           keyPath : true
       },{
           name : 'email' //adding an index 
       }];
   }];
````
This will add an index in the table/objectStore with name email.


## Adding properties to indexes
You can add various properties to indexes like **multiEntry**, **unique** or set how the index needs to track the record with **keyPathValue**.

### Adding multiEntry
In order to add multiEntry property to index you can simply pass another property along with index name stating mulitEntry to be true, for example we would like to have an **addresses** index which will be an array and would like to track each item in array. To do this 

````javascript
   var tables = [{
       name : 'users',
       fields : [{
           name : '_id',
           keyPath : true
       },{
           name : 'email'
       },{
           name : 'addresses'
           multiEntry : true //adding multiEntry
       }];
   }];
````

This will create an addresses index as multiEntry.


### Adding unique
Just like we have added multiEntry property to the field we can also add the unique property to the index. This will set the index to only have unique value else the indexeddb will throw an error if you try to duplicate entries in this index

For example in the the above schema if we were to have email as unique entry then

````javascript
   var tables = [{
       name : 'users',
       fields : [{
           name : '_id',
           keyPath : true
       },{
           name : 'email',
           unique : true
       },{
           name : 'addresses'
           multiEntry : true
       }];
   }];
````

This will set email index as unique property


### Adding keyPathValue
In indexeddb you can set how the index will track its data. If you want set that an property by name which is an object has a property by name firstName and you would like to track the firstName property as an index then you could use the keyPathValue property for the index.

This is actually creating an compound key for the index

````javascript
   var tables = [{
       name : 'users',
       fields : [{
           name : '_id',
           keyPath : true
       },{
           name : 'email',
           unique : true
       },{
           name : 'addresses'
           multiEntry : true
       },{
           name : 'firstName'
           keyPathValue : 'name.firstName' //setting nested key values
       }];
   }];
````

Similarly if you would like to track two or more values as compound key you can pass an array containing the names of those properties. 
For example to make an index that tracks both values together **name.firstName** and **name.lastName** then by the index name **fullName**

````javascript
   var tables = [{
       name : 'users',
       fields : [{
           name : '_id',
           keyPath : true
       },{
           name : 'email',
           unique : true
       },{
           name : 'addresses'
           multiEntry : true
       },{
           name : 'firstName'
           keyPathValue : 'name.firstName'
       },{
           name : 'fullname'
           keyPathValue : ['name.firstName', 'name.lastName'] //creating compound key
       }];
   }];
````