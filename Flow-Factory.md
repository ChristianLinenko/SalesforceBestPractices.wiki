### Overview
Have you ever had some code that you're writing that needs to follow several specific steps each time? We all have and because Salesforce doesn't give us the ability to write switch statements or true state machines (at least natively), it's on us to solve that. Having a large implementation a few years ago I searched around and found this framework. It makes the code super easy to read, implement, and scale. I find it particularly helpful in triggers or complex processes where I have to do some queries, aggregations, callouts, then DML. Let's dive right in.

### Class Definition
* FlowFactory.FlowState - The name of your states, passed around the FlowFactory.Step processStep() methods. Stores all your information including states, previous states, and any variables you need passed around.
* FlowFactory.FlowParent - The class your custom flow factory class derives from.
* FlowFactory.Step - The class your custom flow steps derive from. Each one of these steps have a processStep() and a finish() method. You should do all your querying, callouts, or business logic in the processStep() methods and your DML in your finish() methods.

### Example

### Additional Documentation
[Dreamforce Presentation](https://www.youtube.com/watch?v=0Ch3WTvlvTw)
[Salesforce Documentation](https://developer.salesforce.com/page/The_Flow_Factory_Design_Pattern)
[Flowfactory Github Repo](https://github.com/apurkiss/course-complete/blob/master/Classes/FlowFactory.cls)
