The following screen shows all the values we need to set for the _**tBigMLPredict_1**_ component:

![The configuration properties of the tBigMLPredict_1 component](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/7_tBigMLPredict_1_config/0_configure_tBigMLPredict_crop.png)

Basically you need to do the following:

* Key in your BigML credentials, your _**User**_ and _**API Key**_. _(Please, enter the api_key value without quotes, do not following the recommendation that Talend does in the "Enter a new password" dialog, when is suggesting to "Note: Follow the usual Java convention....")_
* Clear the _**Identifier for the Model**_ field.
* Key in the _**Identifier of the Ensemble**_ of the Ensemble you generated previously in this tutorial ([with BigML](Create the predictive models in BigML)) 
* Check the _**Development mode?**_ field.
* Check the _**Server predictions (remote)**_ field.
* Select the column _**Is_Potential_Customer**_ in the _**Column where the prediction will be saved**_ field.
* And finally, select the column _**Prediction_confidence**_ in the _**Column where the confidence of the prediction will be saved**_ field.

Now it’s time to configure the mapping components.

[Next -> Configure the _**tMap_1**_ mapping component](Configure the tMap_1 mapping component)