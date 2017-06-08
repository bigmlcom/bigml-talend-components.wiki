To execute all the steps in this tutorial you will need to create a developer account in Salesforce.com.

To do this, navigate to the [Salesforce Developer](https://developer.salesforce.com/) homepage, and start the process of creating a new account by clicking on the _**Sign Up**_ button that appears at the top right corner of the screen.

![Sign Up page](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/0_salesforce_account/1_signup.png)

After you’ve completed the short registration form, Salesforce will provision you with a developer environment, and will send you an email once your provisioned account is ready. 

![Sign Up process confirmation page](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/0_salesforce_account/2_activation.png)

The confirmation email will contain an activation link that will bring you to the last step of the sign-up process, where you will choose a password and recovery question.

![Salesforce credentials page](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/0_salesforce_account/3_credentials.png)

Once the form is completed, click on the _**Save**_ button to complete your registration.

![Salesforce internal page](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/0_salesforce_account/4_firstpage_after_signup.png)

Your next step is to activate the Salesforce API in order to allow remote calls to the service from the BigML components in Talend.

## Activating the Salesforce.com API

To activate the API you will need to navigate to the _**Reset My Security Token**_ page, which you can find by clicking the _**My Settings**_ in the menu at the top-right of the screen.

![My Settings menu option](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/0_salesforce_account/5_settings.png)

Once in the _**My Settings**_ page, you will find the option _**Reset My Security Token**_ inside the _**Personal**_ section that you will see at the left side of the screen.  Once you click on it you will see the following screen:

![Reset My Security Token page](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/0_salesforce_account/6_resettoken.png)

In this screen you only need to click on _**Reset Security Token**_ to generate a new security token that will be sent via e-mail. Keep this information in a safe place as you will need to generate a new security token if you lose this.

The next page will give information on the token generation process along with instructions on how to use the Token in combination with your account password to log into the service through the API. 

![Security Token notification](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/0_salesforce_account/7_generatedtokennotification.png)

Et voilà! You are now ready to remotely connect to Salesforce.com.

[Next -> Decide the custom fields of your Leads](Decide-the-custom-fields-of-your-Leads)