### Overview
One of the oldest and and most bomb proof way of implementing Apex code is the Trigger Factory architecture. I've used it in every org I've ever been in (if it hasn't been deployed already) and even new frameworks like [Seperation of Concerns](https://github.com/ChristianLinenko/SalesforceBestPractices/wiki/Seperation-of-Concerns) implement it. One of the biggest problems this solves is if you have more than 1 trigger on an object, you can't control which trigger fires and when. This and the aforementioned SOC framework address those issues.

### How It Works
**Trigger**

    trigger CustomObjectTrigger on Custom_Object__c (after delete, after insert, after undelete, after update, before delete, before insert, before update) 
    {
        TriggerFactory.createHandler();
    }

Notice how we're adding all events and this can also be used on any object. Only create one of these per object.

**Trigger Factory**

    public static void createHandler() 
    {
       // Get the sObjectName we are working with
        sObjectName = ObjectName(trigger.new , trigger.old);
        //check to see if trigger(s) have been disabled via the Trigger Overrides custom setting
        TriggerOverridesSelector tos = new TriggerOverridesSelector();
        bypassTrigger = tos.bypassTrigger(sObjectName);
        System.debug('bypassTrigger: ' + bypassTrigger);
        if (!bypassTrigger) 
        {
            // Get a handler appropriate to the object being processed  
            ITrigger handler = getHandler(Trigger.old, Trigger.new );
            execute(handler);
            //System.debug('Executing Handler for object: '+ sObjectName);
        }
        else 
        {
            //System.debug('NOT Executing Handler for object: '+ sObjectName);
        }
    }

This code is doing a few things. 
#1 It first derives the object name from the trigger context. 
#2 Then it takes object name and checks the kill switches to see if it should fire or not.
#3 If it's enabled, it then calls getHandler which appends _TriggerHandler to the object name and attempts to create an instance of the class. If one doesn't exist it uses the TriggerFactoryHandlerBase class.

**Trigger Handler**

    public with sharing class CustomObject_TriggerHandler extends TriggerFactoryHandlerBase{
        
        
        public override void OnBeforeInsert(List<SObject> newRecords)
        {
            // call some utility class
        }
        
        public override void OnAfterInsert(List<SObject> newRecords)
        {
            // call some utility class
        }
        
        public override void OnBeforeUpdate(List<SObject> oldRecords, List<SObject> updatedRecords, Map<ID, SObject> oldRecordMap, Map<ID, SObject> newRecordMap)
        {
            // call some utility class
        }
        
        public override void OnBeforeDelete(List<SObject> deleteRecords, Map<ID, SObject> deleteRecordsMap)
        {        
            // call some utility class
        }
    }

All this does is override the base class and call the utilities class.

### Summary
As you can see this is a much cleaner implementation of Triggers. Here's a [link](https://github.com/ChristianLinenko/SalesforceBestPractices/tree/master/Frameworks/Trigger%20Factory) to the code in this repo. If you have any questions or concerns, let us know. Happy coding!

### Additional Documentation
[Apex Trigger Factory](https://github.com/ChristianLinenko/SalesforceBestPractices/tree/master/Frameworks/Trigger%20Factory)