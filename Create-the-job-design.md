The metadata schemas are now ready. You can start modeling the integration job that will load the Leads from _Salesforce.com_, which will then send the Leads information to BigML to make predictions, and finally will update the Leads objects into _Salesforce.com_ along with the predicted values. In this case you will see if the Lead will buy your products or not (_**Is_Potential_Buyer**_) and the associated probability.

This will be the final aspect of the job:

![The final aspect of the job](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/0_jobdesign.png)

1. Right-click on the _**Job Designs**_ node at the _**Repository**_ window, and click on the _**Create Job**_ option of the context menu.

    ![Create job context menu](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/2_create_the_job_design/0_createjob_crop.png)

2. A dialog window will appear asking for some general details about your new Job. You can fill the Job _**Name**_ (_leadScoring_), the _**Purpose**_ and the _**Description**_ fields as shown in the next image. When finished, click on the _**Finish**_ button.

    ![Create job - Job Properties](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/2_create_the_job_design/1_createjob_properties.png)

Now, the _Talend Open Studio_ workbench will show the new job design in the _**Repository**_ window. The _**leadsScoring 0.1**_ job will be open, and you should be able to see the BigML components in the _**Palette**_ window, inside the _**Business Intelligence**_ group

![The leadsScoring 0.1 job design window](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/2_create_the_job_design/2_job_window.png)

