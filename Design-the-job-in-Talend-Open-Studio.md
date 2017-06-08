If you did all the previous steps, then you now are ready to implement your integration job.

This will be the final aspect of the job:

![Job design final aspect](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/0_jobdesign.png)

The following are the steps you need to take to build your job.

## Define all metadata objects

The first thing you need to do is define the metadata objects for use in this tutorial: one for the _Salesforce.com Leads_ object and another for the BigML Prediction Model. 

These metadata objects will allow you to graphically define the conversion between the two data formats. (e.g., Age field in the _Salesforce.com_ _Lead_ object maps to the Age field in the BigML predictive model, and so on)

1. [_Salesforce.com_ metadata object](Salesforce.com-metadata-object)    
2. [BigML.com metadata object](BigML.com-metadata-object)

## Define the job design

The metadata schemas are now ready. You can start modeling the integration job that will load the Leads from _Salesforce.com_, which will then send the Leads information to _BigML.com_ to make predictions, and finally will update the Leads objects into _Salesforce.com_ along with the predicted values. In this case you will see if the Lead will become a customer or not (_**Is_Potential_Customer**_) and the associated probability.

1. [Create the job design](Create-the-job-design)
2. [Dropping the required components into the canvas](Dropping-the-required-components-into-the-canvas)
3. [Set the schema metadata for the _**tBigMLPredict_1**_ component](Set-the-schema-metadata-for-the-tBigMLPredict_1-component)
4. [Wiring all components](Wiring-all-components)
5. [Solving the issues with the _Salesforce.com_ components](Solving-the-issues-with-the-Salesforce.com-components)
6. [Configure the _**tMap_1**_ mapping component](Configure-the-tMap_1-mapping-component)
7. [Configure the _**tBigMLPredict_1**_ component](Configure-the-tBigMLPredict_1-component)
8. [Configure the _**tMap_2**_ mapping component](Configure-the-tMap_2-mapping-component)
9. [Configure the _Salesforce.com_ output component](Configure-the-Salesforce.com-output-component)


[Next -> Execute the job in Talend Open Studio](Execute-the-job-in-Talend-Open-Studio)