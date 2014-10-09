Before you start wiring the components, you need to inform the metadata schema that the _**tBigMLPredict_1**_ component will use to send the input data to BigML. This will automatically configure all the _**tMap**_ components when they become connected.

1. Select the _**tBigMLPredict_1**_ component in the canvas, and select the _**Component**_ tab at the bottom of the screen. You will see the configuration properties of the component.

    ![Configuration properties of the tBigMLPredict_1](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/4_bigmlpredict_setup/0_tbigmpredict_schema_properties_crop.png)

2. Change the selection in the _**Schema**_ combo from _**Built-In**_ to _**Repository**_. Click on the _**[…]**_ button that will appear at the left side of the input field. Select the schema object _myBigMLModelSchema_ and click _**OK**_ and _**Save**_ the job.

    ![Schemla selection for the tBigMLPredict_1 component](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/4_bigmlpredict_setup/1_tbigmpredict_schema_selection_crop.png)

[Next -> Wiring all components](Wiring all components)