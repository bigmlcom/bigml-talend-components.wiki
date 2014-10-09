Your new job is ready to be designed, and the first thing to do is drag and drop all the required components into the canvas. Don’t worry about the connections now as we will wire them later.

1. From the _**Repository**_ window (right side of the screen), find the Lead metadata object inside the _**Metadata**_ -> _**Salesforce**_ -> _**mySalesforceCon 0.1**_ tree node and drag it to the canvas.

    ![Select the Lead object](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/3_dropping_components/0_leadobject.png)

2. When the _**Lead**_ object is dropped, a popup appears asking for the type of the component you want to use. In this case, you want to load the data from Salesforce; then, you need to select the _**tSalesforceInput**_ component from the list.

    ![Select the tSalesforceInput component](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/3_dropping_components/1_leadobject_as_inputtype.png)

3. From the _**Palette**_ window (left side of the screen), you need to find the _**tMap**_ component (use the input field _**Find component…**_ that appears on top of the _**Palette**_ window) and drag and drop it at the left side of the _**Lead**_ component. This component will allow you to transform Salesforce _Lead_ objects into _BigML Prediction Model_ objects.

    ![Dropping the tMap_1 component](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/3_dropping_components/2_tmap_1.png)

4. The next component to drop in the canvas at left side of the _**tMap_1**_ component will be our amazing _**tBigMLPredict**_ component, which is the component you are going to use to ask for a prediction based on your  _BigML predictive model_.

    ![Dropping the tBigMLPredict_1 component](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/3_dropping_components/3_tBigMLPredict_1.png)

5. The next component to drop in the canvas at left side of the _**tBigMLPredict_1**_ component will be another _**tMap**_ component. This component will transform the data again, propagating the information from the _BigML Predictive Model_ objects to the _Salesforce Lead_ objects.

    ![Dropping the tMap_2 component](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/3_dropping_components/4_tmap_2.png)

6. The last component you need to drop into the canvas is another _**Lead**_ object from the _**Repository**_ window, as we did in the Step 1. But now, when the popup shows up, you need to select the _**tSalesforceOutput**_ component, because you want to update the predicted data into Salesforce.

    ![Dropping the Lead object as an tSalesforceOutput component](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/3_dropping_components/5_leadobject_as_outputtype.png)

All the needed components are now on the canvas of your job.

[Next -> Set the schema metadata for the _**tBigMLPredict_1**_ component](Set the schema metadata for the tBigMLPredict_1 component)