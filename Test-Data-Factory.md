When I first started developing Salesforce, specifically apex, I was blown away when I had to write unit tests (which are more like regression tests but whatever). I then found that whenever someone makes declarative changes, making a field required, changing the default value, or deleting a field, I found myself scrambling to find all the references in test code and making updates. I also found that SFDC wasn't always giving every apex test method their own execution context and therefore, would potentially break when trying to insert mock data because of duplicate values. We then did some research and found some info, and came up with this framework.

What we came up with is a Test Data Factory based on the [Singleton Design Pattern](https://developer.salesforce.com/page/Apex_Design_Patterns#Singleton). It works similarly to the Trigger Factory design pattern where there is only 1 trigger per object, we do the same for Test code mocks. So instead of having _n_ number of places in code where you're mocking objects, you do it in one place and then just call the Test Data Factory to create those records. It also uses the singleton design pattern to ensure there's only instance of the object specific Test Data Factory floating around during that execution context.







### Additional Documentation
[Apex Unit Testing Best Practices](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_best_practices.htm)
[Salesforce Design Patterns](https://developer.salesforce.com/page/Apex_Design_Patterns)