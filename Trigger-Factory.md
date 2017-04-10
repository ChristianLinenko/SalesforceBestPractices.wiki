### Overview
One of the oldest and and most bomb proof way of implementing Apex code is the Trigger Factory architecture. I've used it in every org I've ever been in (if it hasn't been deployed already) and even new frameworks like [Seperation of Concerns](https://github.com/ChristianLinenko/SalesforceBestPractices/wiki/Seperation-of-Concerns) implement it.

### How It Works
**Trigger**

    trigger CustomObjectTrigger on Custom_Object__c (after delete, after insert, after undelete, after update, before delete, before insert, before update) 
    {
        TriggerFactory.createHandler();
    }

Notice how we're adding all events and this can also be used on any object. Only create one of these per object.




### Additional Documentation
[Apex Trigger Factory](https://github.com/ChristianLinenko/SalesforceBestPractices/tree/master/Frameworks/Trigger%20Factory)