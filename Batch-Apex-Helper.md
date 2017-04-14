#### Overview

In orgs that have a lot of custom apex batchable classes, you'll notice that there's a lot of reused and duplicate code for each process. I took that as an opportunity to create some reusable code and roll it into a framework.

### How It Works

First thing you need to do is to create a new batch helper class that derives off of BatchHelperBase:

    public with sharing class CustomProcessBatchHelper extends BatchHelperBase
    {
        public override Boolean shouldIRun() { return true; }
        public override Id startJob(Integer jobSpace)
        {
            CustomProcessBatchClass cpbc = new CustomProcessBatchClass();
            Id returnId = shouldIRun()  && jobSpace > 0 ?  Database.executeBatch(cpbc) : null;
            return returnId;
        }	
    }

It overrides the BatchHelperBase and returns a Boolean stating should I run or not? The other thing it does is fire a custom batch class. Super simple. Then you need 1 scheduled class and it looks like this.

    public static IBatchHelper getBatchHelper(String batchHelperName)
    {
      IBatchHelper batchHelper = null;
      Type t = Type.forName(batchHelperName + (batchHelperName.containsIgnoreCase('BatchHelper') ? '' : 'BatchHelper'));
      if (t == null) {
          //create instance of the default class
          t = Type.forName('BatchHelperBase');
      }
      batchHelper = (IBatchHelper)t.newInstance();
      return batchHelper;
    }

What this does is it looks for a very Batch class based on a naming convention of "YourHelperName" + "BatchHelper" and create an instance of it. If the code doesn't find it, it'll create an instance of the base class. There's also another bit that is very helpful and that's the ability to chain batches together:

    public static void continueJob(String batchName)
    {
      Map<String, Batch_Apex_Governors__c> batchGovernors = Batch_Apex_Governors__c.GetAll();
      if(batchGovernors.get(batchName) != null && batchGovernors.get(batchName).Chain_Together_Batches__c == true)
        startJob(batchGovernors.get(batchName).Helper_Name__c);
    }

Now based on the same naming convention when the batch job is completed, in the finish() method, if you call continueBatchJob(), it can start another batch process. This is helpful if your batch process is very large and has to keep running until it's completed.

It's very important to consider the naming convention as you'll need to use the same for:
* <yourName>BatchHelper.cls
* <yourName> record in Batch_Apex_Governors__c and in this record you reference the above created <yourName>BatchHelper.cls
* To start this all you do is pass _new BatchableScheduler('<yourName>')_ to your System.schedule().

### Summary
This framework has greatly cleaned up my code base for larger implementations for batch classes. This is about as close to a [Trigger Factory](https://github.com/ChristianLinenko/SalesforceBestPractices/wiki/Trigger-Factory) as you can get for batch apex. Here's a [link](https://github.com/ChristianLinenko/SalesforceBestPractices/tree/master/Frameworks/Batch%20Apex) to the folder in this repo and information on how to install it. If you have any questions let me know. Happy coding!