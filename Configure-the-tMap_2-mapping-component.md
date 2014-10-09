The last mapping, the _**tMap_2**_, is going to propagate the values back to the _Salesforce.com_ Lead model. 

Double-click on the _**tMap_2**_ icon, which will pop up the mapping window, and then apply the following wires:

![tMap_2 configuration window](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/9_tMap_2_config/0_tMap2_config.png)

It’s necessary to wire the fields in order to update the information back into Salesforce. That is, the _**Id**_ that identifies the Lead to be updated, the _**Is_Potential_Buyer**_ with the predicted value and _**Prediction_confidence**_ as the confidence of the previous prediction.

The other unnecessary fields in the right side of the mapping **must be removed**, leaving the configuration with the following state:

![tMap_2 removing unnecessary fields](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/9_tMap_2_config/1_tMap2_config.png)

You also need to transform the _**Prediction_confidence**_ from a decimal number to a percent, multiplying it by 100. This is the value expected by Salesforce. 

To do that, you simply need to edit the _**Expression**_ column of the field and key the expression _**row2.Prediction_confidence * 100**_, as follows:

![tMap_2 percentage expression for Prediction_confidence field](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/9_tMap_2_config/3_tMap2_config.png)

Now you can click on the _**Ok**_ button of the windows to propagate the changes again. 

You can now _**Save**_ the job.

[Next -> Configure the _Salesforce.com_ output component](Configure the Salesforce.com output component)
