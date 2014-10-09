You need to do double-click on the _**tMap_1**_ component, which will generate a new window. 

In this window, you only need to wire each field in the left side (_Leads_) with its corresponding field in the right side (_BigML predictive model_). 

We can do the mapping by dragging and dropping fields from the right to left.

![tMap_1 configuration window](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/8_tMap_1_config/0_tMap1_config_1.png)

There’s still one important thing left to do, which is to wire the _**Id**_ field of the left side of the mapping. Why? Because you need to propagate the _**Id**_ of the Leads in the processing flow, in order to be able to make the updates later in Salesforce (the last step of the process).

As you can see in the image, the last two fields from the left side of the mapping were not wired. We don't need to propagate the _**Is_Potential_Customer__c**_ and _**Prediction_confidence__c**_ fields, because these input fields are not required for the predictions. Instead, they will be the output fields of the predictions we are going to discover using BigML.

![tMap_1 mapping the id field](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/8_tMap_1_config/1_tMap1_config_2_crop.png)

Now you can click on the _**Ok**_ button and accept to propagate the changes clicking on the _**Yes**_ button of the popup windows that will show up. 

You can then _**Save**_ the job.

[Next -> Configure the _**tMap_2**_ mapping component](Configure the tMap_2 mapping component)