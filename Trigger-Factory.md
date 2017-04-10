### Overview
One of the oldest and and most bomb proof way of implementing Apex code is the Trigger Factory architecture. I've used it in every org I've ever been in (if it hasn't been deployed already) and even new frameworks like [Seperation of Concerns](https://github.com/ChristianLinenko/SalesforceBestPractices/wiki/Seperation-of-Concerns) implement it.

### How It Works
**Trigger**

    trigger CustomObjectTrigger on Custom_Object__c (after delete, after insert, after undelete, after update, before delete, before insert, before update) 
    {
        TriggerFactory.createHandler();
    }

Notice how we're adding all events and this can also be used on any object. Only create one of these per object.

**Trigger Factory**

    public static void createHandler() {
       // Get the sObjectName we are working with
        sObjectName = ObjectName(trigger.new , trigger.old);
        //check to see if trigger(s) have been disabled via the Trigger Overrides custom setting
        TriggerOverridesSelector tos = new TriggerOverridesSelector();
        bypassTrigger = tos.bypassTrigger(sObjectName);
        System.debug('bypassTrigger: ' + bypassTrigger);
        if (!bypassTrigger) {
            // Get a handler appropriate to the object being processed  
            ITrigger handler = getHandler(Trigger.old, Trigger.new );
            execute(handler);
            //System.debug('Executing Handler for object: '+ sObjectName);
        }
        else {
            //System.debug('NOT Executing Handler for object: '+ sObjectName);
        }
    }






### Additional Documentation
[Apex Trigger Factory](https://github.com/ChristianLinenko/SalesforceBestPractices/tree/master/Frameworks/Trigger%20Factory)