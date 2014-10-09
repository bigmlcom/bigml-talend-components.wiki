![All components wired](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/5_wiring_components/3_allwired_crop.png)

As you can see in the picture above, the _**Lead**_ components have a little red icon at the right-top corner of the component. This is because they are not still well configured. 

You can configure a component by selecting it in the canvas and then selecting the _**Component**_ tab at the bottom of the screen. 

When you select a component on the canvas, the _**Component**_ tab will show all the aspects that you can configure for this component. The next screen shows the properties of the first _**Lead**_ component (_**tSalesforceInput**_) when it's selected.

![The properties of the Lead tSalesforceInput component](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/6_salesforce_issues/0_configure_Lead1_crop.png)

In this case, the error with the first _**Lead**_ component is a dependency problem as some jar library is missing.

![The tSalesforceInput issue message](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/6_salesforce_issues/1_configure_Lead1_jardependency.png)

But fear not -- you only need to click on the _**Install…**_ button and _Talend Open Studio_ will open a window with all the libraries you need to download and install. The only thing you need to do is click on the _**Download and Install all modules available**_. (If the window shows the button in a disabled state, close the window and click on the _**Install…**_ button again)

![tSalesforceInput required modules window](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/6_salesforce_issues/2_configure_Lead1_jardependency_install_crop.png)

During the installation process some popup windows will open. The first screen will inform you on the installation process, and the last one will ask you to accept all the licenses before downloading and installing the libraries. As such, you will need to click on the _**Accept all**_ button in the last screen.

![Retrieving licenses of the required modules](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/6_salesforce_issues/3_configure_Lead1_install_process.png)

![Download the external modules](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/6_salesforce_issues/4_configure_Lead1_install_accept.png)

Save the changes you made on the _**Job leadScoring 1.0**_, and immediately close the file window of the job to refresh the dependencies you just fixed.

Then open the job design again by double-clicking on the _**leadScoring 1.0**_ file in the _**Repository**_ window, inside the _**Job Designs**_ tree node. 

If a window opens asking you to update some detected changes click the _**Cancel**_ button as you do not want to apply any change to the last _**Lead**_ component.

![Updates detection window](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/6_salesforce_issues/5_openagain.png)

If you accurately executed all the previous steps, after you’ve saved the changes (Ctrl+S or Cmd+S in Mac), the new job design will appear without the error icon in the first and last _**Leads**_ components, as shown in the following picture:

![The job design without errors](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/6_salesforce_issues/6_openagain_noLead_errors_crop.png)


[Next -> Configure the _**tBigMLPredict_1**_ component](Configure the tBigMLPredict_1 component)