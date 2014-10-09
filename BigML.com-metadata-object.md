Now it’s time to define the metadata for the BigML predictive model.

You currently have to do this operation manually, but in the near future BigML will provide a wizard to do this 
activity, similar to how Talend connects with Salesforce.com.  

You can manually perform this task as follows:

1. At the _**Repository**_ window, right-click on the _**Metadata**_ -> _**Generic Schemas**_ node, and click on the _**Create generic schema**_ option of the context menu.

    ![Create a generic schema for BigML model](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/1_bigml_metadata/0_create_bigml_metadata_crop.png)

2. A popup window will show up with a two-step wizard. In the first step, you will be asked to provide information about the schema _**Name**_ (_myBigMLModelSchema_), the _**Purpose**_ and the _**Description**_. Once completed, click the _**Next >**_ button.

    ![Create new generic schema - Define properties](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/1_bigml_metadata/1_create_bigml_metadata.png)

3. You need to provide information about the schema _**Name**_, a _**Comment**_ and also add columns for all of the predictive model fields that you are going to use as input/output fields for predictions. You may recall that  these were the fields in the _Dataset_ object that were used to generate the predictive models in BigML. The fields are show in the next picture. Once completed, click on the _**Finish**_ button

    ![Create new generic schema - Update the existing Schema](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/1_bigml_metadata/2_create_bigml_metadata.png)

    _Talend_ does not accept blank spaces in the column names and as such you’ll need to replace the spaces with the underscore character ('__'), as we did with _**Civil_State**_, _**Events_Attended**_, _**Is_Potential_Buyer**_, and _**Prediction_confidence**_ fields.

    All the fields are the String type other than _**Events_Attended**_ (_Double_), _**Is_Potential_Buyer**_ (_Boolean_) and _**Prediction_confidence**_ (_Double_).

    The _**Prediction_confidence**_ must be defined with a _**Length**_ of _**8**_ and a _**Precision**_ of _**5**_.

    The first seven fields of this metadata object will be the input fields for the _BigML Predictive Model_, and the last two fields will hold the output data of the predictive model: the prediction value (if the Lead is a potential customer) and the prediction's confidence.

4. Once the operation is finished, you will see the following tree structure at the _**Repository**_ window, inside the _**Generic schemas**_ node:

    ![myBigMLModelSchema schema structure](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/1_bigml_metadata/3_create_bigml_metadata_crop.png)


[Come back -> Design the job in Talend Open Studio](Design the job in Talend Open Studio)