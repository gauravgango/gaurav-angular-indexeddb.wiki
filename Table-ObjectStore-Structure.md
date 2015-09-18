#  Creating Table/ObjectStore Structure

## Basic
In creating database you have seen that **tables** variable was directly added to the **setDbTables** function. Here you will learn to create various types of tables structure by simply creating an array of objects.  

First create an array like
````javascript
 var tables = [
];
````

In the array **tables** keep adding objects. Each object will represent schema of an table/objectStore

### Naming Table/ObjectStore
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
           name : '_id',
           keyPath : true
       }];
   }];
````

Just give the **name** property indicating the name of keyPath and set property **keyPath** to true.



