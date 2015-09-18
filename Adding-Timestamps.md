# Timestamps

##Add Timestamps
In the table/objectStore you can add a **timestamp** to each object value to you store by passing **timeStamps** property along with table name property as true. Thus when adding a object value to the table/objectStore you will also see two new properties **createAt** and **updatedAt**.

````javascript
   var tables = [{
         name : 'users',
         timeStamps : true,
         fields : [{
       ....     
    }]
````


The time instances are stored as integer values for date manipulation to be easy using the following method internally

````javascript
   var createdAt = Date.parse(Date());
````

As the name suggest the createAt will store the time instance of created at and updated at will updated when you update any of the object value.

In

## Adding Timstamps as indexes

By default the **timeStamps** would not yield any indexes, in order to create them as indexes you have to pass another property **indexOnTimeStamps** as true.

````javascript
   var tables = [{
         name : 'users',
         timeStamps : true,
         indexOnTimeStamps : true,
         fields : [{
       ....     
    }]
````