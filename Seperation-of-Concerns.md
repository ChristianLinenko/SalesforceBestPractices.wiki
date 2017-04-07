### Overview
Apex can be a tough programming language to wrap your head around. Not in what it does, but what it doesn't. One thing you can do is to implement a framework that makes your code readable, reusable, and really bulkified (the 3 R's). Separation of Concerns (SOC) is that framework and can be very useful for your org regardless of scale.

### Unit of Work (UOW)
Before we start talking about the layers let's spend a few minutes talking about Unit of Work (SObjectUnitOfWork). UOW is a slick data structure that allows you to insert, update, delete, and even create relationships with 1 simple call. It does this by storing the records that need to be created in various data structures inside itself, then when you call uow.commitWork(), commits all the staged DML in the most optimized way possible. This is how it works.

**Creating a new UOW**

	SObjectUnitOfWork uow = new SObjectUnitOfWork(new Schema.SObjectType[] {
	        Account.SObjectType,
	        Contact.SObjectType,
	        Case.SObjectType
	});

**Adding records to the UOW**
Now that we have the UOW created, we need to add stuff to it. For this example, let's say that we need to each time an account is processed in a trigger, we need to check to see if the account has a custom field appended to the name and if not, we need to update the name, then create a new case and link it to the account and also create a new contact (stupid I know).

	public static void doCrazyMethod(SObjectUnitOfWork uow)
	{
	    List<Account> accs = [SELECT Id, Name FROM Account WHERE Custom_Field__c != null];
	    for(Account a: accs)
	    {
	        if(!a.Name. endsWithIgnoreCase(a.Custom_Field__c)
	        {
	            a.Name += (' (' + a.Custom_Field__c + ')');
	            uow.registerDirty(a);
	            Contact con = new Contact(
	                firstName = 'Steve',
	                lastName = 'Perry',
	                email = 'StevePerry@journey.com',
	                AccountId = a.Id
	            );
	            uow.registerNew(con);
	            Case c = new Case(
	                Subject = 'Update Account Name',
	                Description = 'We updated the account name in code, deal with it',
	                AccountId = a.Id
	            );
	            uow.registerNew(c);
	            uow.registerRelationship(c, Case.ContactId, con);
	        }
	    }
	}

As you can see we're doing inserts, updates, and also registering a new relationship between the case and the newly created contact. UOW is intelligent enough to recognize that the record hasn't been created yet, and to wait for after the DML happens before inserting the case with the contact Id.

**Committing DML using UOW**

	//create UOW
	SObjectUnitOfWork uow = new SObjectUnitOfWork(new Schema.SObjectType[] {
	    Account.SObjectType,
	    Contact.SObjectType,
	    Case.SObjectType
	});
	  
	//gather the DML
	doCrazyMethod(uow);
	  
	//commit work
	uow.commitWork();

**Other UOW Considerations**
Commit Work method has additional parameters.
* uow.commitWork(Boolean bCreateSavePoint, Boolean bAllOrNone)
* bCreateSavePoint - Do you want to create a save point or not? 
* bAllOrNone - Do you want to fail if any record fails? 
UOW does NOT support upserts.
* You'll need to use inserts and updates separately.

### SOC Layers
**Domain Layer**
* The business logic layer. 
* Called from the service layer to invokes business specific logic.
* Either adds records that need to be DML'ed to Unit of Work, or updates them specifically.

**Service Layer**
* This layer acts as the orchestrator.
* Creates Unit of Work.
* Calls various domain layers to invoke business logic.
* Commits Unit of Work.

**Selector Layer**
* The most straight forward layer. 
* This code is designed to act as the query layer, executing all SOQL queries. 

There should only be one of each of these layers per object. So if you have a custom object called Onboarding__c, you would have OnboardingsSelector.cls, OnboardingsService.cls, and OnboardingsDomain.cls. Object names in class definitions must be plural.

### Examples
I know what you're thinking, "that's all well and good but until I see it in action it's not going to stick." Then let's run through some examples.

**Using SOC with Visualforce Pages**
![SOC - VF](https://github.com/ChristianLinenko/SalesforceBestPractices/blob/master/Documentation/SOC%20-%20VF.png)

**Using SOC from a Trigger**
![SOC - VF](https://github.com/ChristianLinenko/SalesforceBestPractices/blob/master/Documentation/SOC%20-%20Trigger.png)
	 	 	 
**Using SOC from a REST Service**
![SOC - VF](https://github.com/ChristianLinenko/SalesforceBestPractices/blob/master/Documentation/SOC%20-%20VF.png)

**Other Notes on Flow**
* If 2 or more domain layers are going to share the same query, then the Service layer will call the Selector class and pass the results to the Domain layers.
* The utmost layers, typically the trigger (in the overladed method in the SObjectDomain class), controller, or rest service, should wrap the call to the service or domain layer in a try/catch.
* In the case where a trigger's Domain layer is calling 1 method that isn't doing any DML (before insert/update on the triggered records), then calling a Service layer isn't necessary.

### Summary
We really are shooting for a 1 size fits all solution and it really does give us a clear understanding of where logic lives. If you have any questions, don't hesitate to ask. A link to the folder in this repo can be found [here](https://github.com/ChristianLinenko/SalesforceBestPractices/tree/master/Frameworks/SOC). Happy coding!

### Additional Documentation
[Separation of Concerns Framework](https://github.com/ChristianLinenko/SalesforceBestPractices/tree/master/Frameworks/SOC).