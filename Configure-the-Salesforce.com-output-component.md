Now we need to configure the last _**Lead**_ component of the flow diagram. This component will propagate the changes/updates of our Leads to Salesforce. 

**Be careful!** By default, this component is configured to execute _**Insert**_ statements, and you need to change the option to be _**Update**_ statements.

![tSalesforceOutput component - configure the Action property](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/10_tSalesforceOutput_config/0_config.png)

You also need to re-adapt the _**Schema**_ structure of this component, as we removed some fields of the output of the previous component (_**tMap_2**_).

You only need to click on the _**Sync columns**_ button and the component will reconfigure itself. 

_**Save**_ the job and you are done!!! 

Now you only need to run the job to see how it works!

[Next -> Execute the job in Talend Open Studio](Execute the job in Talend Open Studio)