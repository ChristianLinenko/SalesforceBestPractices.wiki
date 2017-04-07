### Overview

When I first started developing Salesforce, specifically apex, I was blown away when I had to write unit tests (which are more like regression tests but whatever). I then found that whenever someone makes declarative changes, making a field required, changing the default value, or deleting a field, I found myself scrambling to find all the references in test code and making updates. I also found that SFDC wasn't always giving every apex test method their own execution context and therefore, would potentially break when trying to insert mock data because of duplicate values. We then did some research and found some info, and came up with this framework.

What we came up with is a Test Data Factory based on the [Singleton Design Pattern](https://developer.salesforce.com/page/Apex_Design_Patterns#Singleton). It works similarly to the Trigger Factory design pattern where there is only 1 trigger per object, we do the same for Test code mocks. So instead of having _n_ number of places in code where you're mocking objects, you do it in one place and then just call the Test Data Factory to create those records. It also uses the singleton design pattern to ensure there's only instance of the object specific Test Data Factory floating around during that execution context. The framework also handles DML, assigning parent and child records, record types, more than 1 records, etc...

### Example
    Account a = new Account();
    a.Name = 'Test Account';
    insert a;
As you can see the only field that's required on account is Name. What happens if someone adds another required field for whatever reason. Then you're going to have find everywhere in test code (well all code really) that you're mocking data and update those references. Instead you can use the Test Data Factory and the derived Test Data Generators (TDG).

    /* the account test data generator */
    @isTest
    public class Account_TDG extends TestDataGenerator
    {
        // This is a singleton; getInstance enforces the creation of this class only one time during a test, so we don't hit duplicate value issues on the seed values
        private static Account_TDG instance = null;
        private static Integer uniqueVal;
        //private static Custom_Object__c customObj = null;

        private Account_TDG()
        {
            setSeedValues();
        }

        public static Account_TDG getInstance()
        {
            if(instance == null) instance = new Account_TDG();
            return instance;
        }

        public override List<sObject> createObjects(Schema.SObjectType targetType, Integer numberOfRecords, String recordTypeDeveloperName)
        {

            createDependentObjects();

            List<sObject> sObjectList = new List<sObject>();

            Id recordTypeId = recordTypeDeveloperName == NULL ? NULL : Utilities.GetRecordTypeByDeveloperName(recordTypeDeveloperName, 'Account').Id;

            for (Integer i = 0;i < numberOfRecords;i++) {
                sObject testSObject = targetType.newSObject();
                if (recordTypeId != NULL && String.valueOf(recordTypeId).length() > 4) {
                    testSObject.put('RecordTypeId',recordTypeId);
                }
                testSObject.put('Name','Test Account ' + i);
                //testSObject.put('Unique_Field__c', uniqueVal);
                //testSObject.put('Custom_Object_Lookup__c', customObj.Id);
                sObjectList.add(testSObject);
                uniqueVal++;
            }
            return sObjectList;
        }

        public override void createDependentObjects()
        {
            // add custom object relations here
            //customObj = (Custom_Object__c)TestDataFactory.createRecord('Custom_Object__c');
        }

        public override void setSeedValues()
        {
            uniqueVal = 1111111;
        }

        public override void AfterInsert() {}
    }

As you can see in the TDG it's setting all the necessary fields for the account that can be created. To invoke it in your test class now all you have to do is:

    Account a = (Account)TestDataFactory.createRecord('Account');

As you can see it's much cleaner. So now instead of finding all places where you're creating account records and updating the default values they're setting, you only have to do it in 1 spot. Also because of the getInstance() call in the TDG, there will only be 1 of these instances floating around.

### Summary
Over the years this has become my go to method for test data. There's just about every overloaded method you can imagine and at the end of the day, this is crazy useful. If anyone has any questions or has any suggestions on how to make it better, let us know. We're always looking to make our lives as SFDC developers easier. A link to the folder in this repo can be found [here](https://github.com/ChristianLinenko/SalesforceBestPractices/tree/master/Frameworks/Test%20Data%20Factory). Happy coding!!!

### Additional Documentation
[Apex Unit Testing Best Practices](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_best_practices.htm)
<br/>
[Salesforce Design Patterns](https://developer.salesforce.com/page/Apex_Design_Patterns)