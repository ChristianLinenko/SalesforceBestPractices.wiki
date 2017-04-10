### Overview
Have you ever had some code that you're writing that needs to follow several specific steps each time? We all have and because Salesforce doesn't give us the ability to write switch statements or true state machines (at least natively), it's on us to solve that. Having a large implementation a few years ago I searched around and found this framework. It makes the code super easy to read, implement, and scale. I find it particularly helpful in triggers or complex processes where I have to do some queries, aggregations, callouts, then DML. Let's dive right in.

### Class Definition
* FlowFactory.FlowState - The name of your states, passed around the FlowFactory.Step processStep() methods. Stores all your information including states, previous states, and any variables you need passed around.
* FlowFactory.FlowParent - The class your custom flow factory class derives from.
* FlowFactory.Step - The class your custom flow steps derive from. Each one of these steps have a processStep() and a finish() method. You should do all your querying, callouts, or business logic in the processStep() methods and your DML in your finish() methods.

### Example
	public with sharing class CustomFlow extends FlowFactory.FlowParent
	{
		@future(callout = true)
		public static void executeFlowAsync(String accountsString)
		{
			CustomFlow cFlow = new CustomFlow();
			cFlow.executeFlow(bAsync, (List<Account>)JSON.deserialize(accountsString, List<Account>.class));
		}

		public FlowFactory.FlowState executeFlow(Boolean bAsync, List<Account> accounts)
		{
			ContactFlowState state = new CustomFlowState(accounts, bAsync);
			FlowFactory.Step step;
			step = new QuerySomeData();// first step class instance
			step.stepName = QuerySomeData.class.toString();// first step name
			processSteps(step, state);// process the step, kick off the process
			return state;
		}

		public class CustomFlowState extends FlowFactory.FlowState
		{
			public Boolean bAsync { get; set; }
			public List<Account> accounts { get; set; }
			
			public CustomFlowState(List<Account> accs, Boolean b)
			{
				accounts = accs;
				bAsync = b;
			}
		}

		public class QuerySomeData extends FlowFactory.Step 
		{
			public override FlowFactory.Step processStep(FlowFactory.FlowState fs)
			{
				CustomFlowState state = (CustomFlowState) fs;
				state.steps.add(this);		
				// do your querying and aggregations prepping for the callout
				this.nextStep = createInstance(MakeCallout.class.toString());
				return this.nextStep;
			} 

			public override void finish()
			{
			}
		}

		public class MakeCallout extends FlowFactory.Step 
		{
			public override FlowFactory.Step processStep(FlowFactory.FlowState fs)
			{
				CustomFlowState state = (CustomFlowState) fs;
				state.steps.add(this);		
				// make callout to wherever
				this.nextStep = createInstance(DoDML.class.toString());
				return this.nextStep;
			} 

			public override void finish()
			{
			}
		}

		public class DoDML extends FlowFactory.Step 
		{
			public override FlowFactory.Step processStep(FlowFactory.FlowState fs)
			{
				System.debug('Processing Flow Step: ContactServiceSync');
				CustomFlowState state = (CustomFlowState) fs;
				state.steps.add(this);		
				// get your records ready to be updated, actual DML will happen in finish method
				this.nextStep = createInstance(CompleteFlow.class.toString());
				return this.nextStep;
			}

			public override void finish()
			{
				// do your DML in the finish method
				CustomFlowState state = (CustomFlowState) fs;
				try
				{
					// do DML
				}
				catch(Exception e)
				{
					Logger.exception(e);
				}
			}
		}

		public class CompleteFlow extends FlowFactory.Step 
		{
			public override FlowFactory.Step processStep(FlowFactory.FlowState fs)
			{
				CustomFlowState state = (CustomFlowState) fs;
				state.steps.add(this);		
				return null;//ends flow
			}

			public override void finish(FlowFactory.FlowState fs)
			{
			}
		}
	}



### Summary

### Additional Documentation
[Dreamforce Presentation](https://www.youtube.com/watch?v=0Ch3WTvlvTw)
[Salesforce Documentation](https://developer.salesforce.com/page/The_Flow_Factory_Design_Pattern)
[Flowfactory Github Repo](https://github.com/apurkiss/course-complete/blob/master/Classes/FlowFactory.cls)
