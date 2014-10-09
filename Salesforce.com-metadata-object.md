These are the steps you need to follow to define the Salesforce.com metadata object:

1. Create a new Salesforce.com connection. At the _**Repository**_ window, right-click on the _**Salesforce**_ item inside _**Metadata**_, and click on the option _**Create Salesforce Connection**_. 

    ![Create Salesforce Connection](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/0_salesforce_metadata/0_createsalesforcecon_crop.png)

2. After you click on this option a window will appear informing you that some dependencies are required. Click the _**Close**_ button to continue, and click the _**Download and install all the modules available**_.

    ![Download and install all the modules available](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/0_salesforce_metadata/2b_missinglibraries_window.png)

3. Click on the _**Accept all**_ button of the _**Review Licenses**_ dialog. The dependency libraries will be downloaded and installed (servlet-api-3.0.jar).

    ![Accept all in Review Licenses dialog](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/0_salesforce_metadata/2c_acceptlicenses.png)

4. The _**New Salesforce**_ dialog window will show up with a four step wizard, although only the first two will be necessary. In the first screen, you need to provide information on some general properties of the new connection, like the _**Name**_ (_mySalesforceConn_), the _**Purpose**_, and a short  _**Description**_. When finished, you can click on the _**Next >**_ button

    ![New Salesforce Dialog - Define the Properties](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/0_salesforce_metadata/3a_createsalesforcecon_step1.png)

5. On the second screen you will be asked for your _Salesforce.com_ credentials. You will need to have the remote access credentials of your Salesforce account that you created in the earlier stage of this tutorial. (Remember that the remote password is the concatenation of your user password and the remote _API Key_)

    ![New Salesforce Dialog - Access Credentials](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/0_salesforce_metadata/3b_createsalesforcecon_step2_1.png)

6. The _**Finish**_ button will be enabled after the connection properties are checked. To do so, you need to click on the _**Check login**_ button. If everything goes well, the following dialog will then appear. Click the _**Finish**_ button to continue.

    ![New Salesforce Dialog - Check connection](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/0_salesforce_metadata/3b_createsalesforcecon_step2_2.png)

The Salesforce connection has been created and configured. Now we are going to establish the metadata for the Leads objects.

1. Right mouse-click on the newly created Salesforce Connection (_mySalesforceConn_), and then click on the _**Retrieve Salesforce Modules**_ option of the menu.

    ![Retrieve Salesforce Modules](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/0_salesforce_metadata/4_create_leads_metadata_crop.png)

2. A popup window will appear showing all the business objects available on your Salesforce account. You’ll need to find and check the _**Lead**_ object, wait until the system updates the _**Creation Status**_ column with the Success value, and then click on the _**Finish**_ button.

    ![New Schema in connection mySalesforceConn](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/0_salesforce_metadata/5_create_leads_metadata.png)

3. At the _**Repository**_ window, expand the _**Lead**_ nodes inside the _**mySalesforceConn 0.1**_. You will see the following tree structure. All the custom fields we created before in this tutorial will appear with the suffix  _**__c**_:

    ![Schema in connection mySalesforceConn tree structure](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/0_salesforce_metadata/6a_create_leads_metadata_crop.png)

4. You need only to select fields that are needed to calculate the predictive scoring. To do so, do double-click on the _**Salesforce**_ -> _**Lead**_ -> _**Lead**_ tree node (the schema) and the following window shows up:

    ![Update Schema Lead](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/0_salesforce_metadata/7_create_leads_metadata_requiredfields.png)

5. Delete all the fields that are not needed, leaving only those shown in the next picture:

    ![Selecting only the required fields in the Schema of the Lead](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/0_salesforce_metadata/8a_create_leads_metadata_selectedfields_crop.png)

    The selected fields are: _**Id**_ (to update the Lead object in _Salesforce.com_), _**Age__c**_, _**Civil_State__c**_, _**Gender__c**_, _**Studies__c**_, _**Occupation__c**_, _**Incomes__c**_, _**Events_Attended__c**_, _**Is_Potential_Buyer__c**_, _**Prediction_confidence__c**_.

6. Change the _**Nullable**_ property of the _**Is_Potential_Buyer__c**_ field from _**false**_ to _**true**_.

    ![Setting the Nullable property in some Lead fields](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/0_salesforce_metadata/9_create_leads_metadata_nullablefields.png)

7. Be careful with the _Double_ or _Float_ field types. The metadata generator does not recognize the Length and Precision of these fields in Salesforce. In this specific case, you will need to change the configuration of the _**Prediction_confidence__c**_ field to a _**Length**_ to _**5**_ and a _**Precision**_ to _**2**_.

    ![Setting the Precision property in some Lead fields](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/0_salesforce_metadata/10_create_leads_metadata_confidence_precision.png)

8. Now you can click the _**Finish**_ button. A dialog asking if you want to propagate the modifications to all the jobs will show up--you will only need to click the _**Yes**_ button and then the _**Ok**_ button

The metadata information for the Lead objects in Salesforce has now been defined!


[Next -> BigML.com metadata object](BigML.com metadata object)