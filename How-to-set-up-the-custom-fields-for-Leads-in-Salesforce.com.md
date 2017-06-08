To get started, visit the Salesforce.com homepage and click on the _**Login**_ option that appears at the top right corner of the screen.

![Salesforce Home Page](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/1_salesforce_custom_fields/1_login_link.png)

![Salesforce Login window](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/1_salesforce_custom_fields/2_login_window.png)

Once inside, the Setup page should appear. If not, you can navigate to the page by clicking in the _**Setup**_ option in the top right corner of the screen.

![Setup top menu option](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/1_salesforce_custom_fields/3_setup_link.png)

Inside the _**Setup**_ page, you will find a big menu of options on the left hand side. The options are grouped by the following categories: _**Administer**_, _**Build**_, _**Deploy**_ and _**Monitor**_.

![Fields link](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/1_salesforce_custom_fields/4_fields_link.png)

Within the _**Build**_ option, you can click on the sub-options (branches) _**Customize**_ and _**Leads**_ of the tree. A set of new options will appear. Inside the _**Leads**_ section is where we will found the option we are looking for: _**Fields**_. 

The _**Fields**_ page will allow you to add custom fields to the Leads object.

The screen is divided into two groups of fields. The first group is named _**Lead Standard Fields**_, which, as the name suggests, is the list of standard fields defined by Salesforce. The second group, _**Lead Custom Fields & Relationships**_, is where we will do our work.

![Custom fields section](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/1_salesforce_custom_fields/5_customfields_box.png)

The process of creating new fields is pretty straightforward.  This document will give you information for the fields pertaining to our tutorial; you can use the default value for the remaining fields.

This is the table with all the data you need to know in order to create the new custom fields. You can start the creation process by clicking the _**New**_ button.

<table>
  <tr>
    <th>Name</th>
    <th>Type<br></th>
    <th>Field Name<br></th>
    <th>Values<br></th>
  </tr>
  <tr>
    <td>Age</td>
    <td>Picklist</td>
    <td>Age</td>
    <td>Until 18<br>Between 19 and 25<br>Between 26 and 30<br>Between 31 and 40<br>Between 41 and 50<br>Between 51 and 65<br>More than 65</td>
  </tr>
  <tr>
    <td>Civil State</td>
    <td>Picklist</td>
    <td>Civil_State<br></td>
    <td>Married<br>Divorced<br>Separated<br>Single<br>Widower<br>Other</td>
  </tr>
  <tr>
    <td>Gender</td>
    <td>Picklist</td>
    <td>Gender</td>
    <td>Man<br>Woman</td>
  </tr>
  <tr>
    <td>Studies</td>
    <td>Picklist</td>
    <td>Studies<br></td>
    <td>Primary not completed<br>Primary completed<br>High school not completed<br>High school completed<br>University/higher education not completed<br>University/higher education completed<br>Postgraduate not completed<br>Postgraduate completed</td>
  </tr>
  <tr>
    <td>Occupation</td>
    <td>Picklist</td>
    <td>Occupation</td>
    <td>Retired<br>Worker<br>Self employer<br>Unemployed<br>Student<br>Federal worker<br>Entrepreneur / Employer<br>Other</td>
  </tr>
  <tr>
    <td>Incomes</td>
    <td>Picklist</td>
    <td>Incomes<br></td>
    <td>Under 25K<br>Between 25K and 50K<br>Between 50K and 100K<br>More tan 100K</td>
  </tr>
  <tr>
    <td>Events Attended</td>
    <td>Number<br></td>
    <td>Events_Attended<br></td>
    <td>Length: 2<br>Decimal places: 0<br>Default value: 0<br></td>
  </tr>
  <tr>
    <td>Has Bought</td>
    <td>Checkbox<br></td>
    <td>Has_Bought</td>
    <td>Unchecked</td>
  </tr>
  <tr>
    <td>Is Potential Customer</td>
    <td>Checkbox</td>
    <td>Is_Potential_Customer</td>
    <td>Unchecked</td>
  </tr>
  <tr>
    <td>Prediction confidence</td>
    <td>Percent</td>
    <td>Prediction_confidence</td>
    <td>Length: 5<br>Decimal places: 2<br>Default value: 0.0<br></td>
  </tr>
</table>

As you can see, there are two more fields that are missing: the _**Priority**_ and _**Priority Indicator**_ fields. These have been left out of the table because they are formula fields which require some extra explanation for you to define them correctly.

The _**Priority**_ field should hold a score between 0 and 5, based on the combinations from the values of the fields _**Is Potential Customer**_ and _**Prediction Confidence**_. Lower values will be better, meaning the Lead has a higher priority of become our customer.

The _**Priority Indicator**_ should be able to visually show our sales team the relative strength of a lead, in order to establish appropriate priorities.

The following table shows the rules (left side of the table) that we will use to calculate the values of the new fields (right side of the table):

<table>
  <tr>
    <th colspan="2">AND</th>
    <th rowspan="2">Priority</th>
    <th rowspan="2">Priority Indicator<br></th>
  </tr>
  <tr>
    <th>Is Potential Customer<br></th>
    <th>Prediction confidence<br></th>
  </tr>
  <tr>
    <td>True</td>
    <td>Confidence &gt; 0.60<br></td>
    <td>0</td>
    <td><img alt="Buy with high probability indicator" src="https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/1_salesforce_custom_fields/6a_rulestable_green_high.png"/></td>
  </tr>
  <tr>
    <td>True</td>
    <td>0.40 &lt; Confidence &lt; 0.60<br></td>
    <td>1</td>
    <td><img alt="Buy with medium probability indicator" src="https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/1_salesforce_custom_fields/6b_rulestable_green_medium.png"/></td>
  </tr>
  <tr>
    <td>True</td>
    <td>Confidence &lt; 0.40<br></td>
    <td>2</td>
    <td><img alt="Buy with low probability indicator" src="https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/1_salesforce_custom_fields/6c_rulestable_green_low.png"/></td>
  </tr>
  <tr>
    <td>False</td>
    <td>Confidence &lt; 0.40<br></td>
    <td>3</td>
    <td><img alt="Doesn't buy with low probability indicator" src="https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/1_salesforce_custom_fields/6d_rulestable_red_low.png"/></td>
  </tr>
  <tr>
    <td>False</td>
    <td>0.40 &lt; Confidence &lt; 0.50<br></td>
    <td>4</td>
    <td><img alt="Doesn't buy with medium probability indicator" src="https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/1_salesforce_custom_fields/6e_rulestable_red_medium.png"/></td>
  </tr>
  <tr>
    <td>False</td>
    <td>Confidence &gt; 0.50<br></td>
    <td>5</td>
    <td><img alt="Doesn't buy with high probability indicator" src="https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/1_salesforce_custom_fields/6f_rulestable_red_high.png"/></td>
  </tr>
</table>

To set up these fields in Salesforce, we are going to use the Formula type, as mentioned earlier.

For the _**Priority**_ field we need to take the following steps:

1. Click on to the _**New**_ button;
2. Select _**Formula**_ in the _**Choose Field Type**_ wizard step, and click _**Next**_ button;
3. Enter the text “_**Priority**_” inside the _**Field Label**_ form input; leave the _**Field Name**_ as default;
4. Select _**Number**_ as the output type of this formula. Set 0 _**Decimal Places**_, and click on the _**Next**_ button;
5. Now you will be in the _**Enter formula**_ step. Make sure the _**Advanced Formula**_ tab is selected and then paste the following formula in the textarea field;

>IF( Is_Potential_Customer__c, IF(  Prediction_confidence__c >= 0.60, 0, IF(  AND(Prediction_confidence__c > 0.40, Prediction_confidence__c < 0.60), 1, 2)), IF( Prediction_confidence__c <= 0.40, 3, IF( AND(Prediction_confidence__c > 0.40, Prediction_confidence__c < 0.50), 4, 5)))

6. Finally, you will need to select the option _**Treat blank fields as blanks**_, in order to be sure that those leads without predictions are not going to be prioritized.

The name of the fields in the formulas and the API will be something like _**Age__c**_. Salesforce automatically adds the “_**__c**_” suffixes to the custom fields in order to differentiate them from the standard fields.

Before starting the creation of the _**Priority Indicator**_ field, you will need to upload the indicator images in the _**Documents**_ tab of the Salesforce service. The _**Documents**_ tab is not visible by default, but can be found by clicking the plus (+) button at the end of the names of the main tabs (left side). 

You can download the indicator images used in this tutorial from this [link](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/1_salesforce_custom_fields/lead_indicator_images.zip).

![Open Documents section](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/1_salesforce_custom_fields/7a_showdocumentssection.png)

Then, when the _**Documents**_ section becomes visible, you can begin uploading images by clicking the _**New**_ button, as shown in the following picture:

![Documents section](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/1_salesforce_custom_fields/7b_documentssection.png)

The picture above shows how the screen will look after all the images have been uploaded to the server.

After clicking on the _**New**_ button, Salesforce will ask for the image details, allowing you to upload the image to the server. The following picture shows how to upload the “_**Green High Indicator**_” image.

![Upload new document window](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/1_salesforce_custom_fields/7c_documentimages.png)

Once the image has been uploaded, you will see a presentation of the final result, where the image will be shown. Now you  should copy a link to the image and save it in a safe place as you’ll  need it later on when configuring the _**Priority Indicator**_ formula.

![Indicator details window](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/1_salesforce_custom_fields/8_images_links.png)

As soon all the indicator images are uploaded.

Now you can set up the _**Priority Indicator**_ field with the correct images based on the _**Priority**_ field value:

1. Go back to the _**Fields**_ screen of the Leads;
2. Once there, click on the _**New**_ button in the _**Lead Custom Fields & Relationships**_ section;
3. Select “Formula” and click _**Next**_. And select **Text** as the output type of this formula.
4. Now you will seeing the _**Enter formula**_ step. Select the _**Advanced Formula**_ tab and paste the following code to change the image URL with those you created when you uploaded the indicator images:

    >CASE( Priority__c, 0, IMAGE("https://c.na17.content.force.com/servlet/servlet.ImageServer?id=015o0000000BbVv&oid=00Do0000000a9cT&lastMod=1412700313000", "Highest"), 1, IMAGE("https://c.na17.content.force.com/servlet/servlet.ImageServer?id=015o0000000BbWj&oid=00Do0000000a9cT&lastMod=1412700490000", "High"), 2, IMAGE("https://c.na17.content.force.com/servlet/servlet.ImageServer?id=015o0000000BbWy&oid=00Do0000000a9cT&lastMod=1412700297000", "Medium"), 3, IMAGE("https://c.na17.content.force.com/servlet/servlet.ImageServer?id=015o0000000BbX3&oid=00Do0000000a9cT&lastMod=1412700262000", "Low"), 4, IMAGE("https://c.na17.content.force.com/servlet/servlet.ImageServer?id=015o0000000BbXN&oid=00Do0000000a9cT&lastMod=1412700279000", "Very Low"), IMAGE("https://c.na17.content.force.com/servlet/servlet.ImageServer?id=015o0000000BbXS&oid=00Do0000000a9cT&lastMod=1412700243000", "Lowest"))

5. Finally, you need to select the option Treat blank fields as blanks, in order to be sure that those leads without predictions are not going to be prioritized.

Now it’s time to go to the _**Leads**_ tab and configure a new view to help you visualize your leads in a more effective way. 

To do so, you need to add the following columns in the new view: _**Is Potential Customer**_, _**Prediction confidence**_, _**Priority**_, _**Priority Indicator**_.

![Leads priority custom view](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/1_salesforce_custom_fields/9_theleads.png)

You can test the formulas (priority value and indicator) by changing the values of the _**Is Potential Customer**_ and _**Prediction confidence**_ fields. Remember to refresh the screen in order to get the new calculated values, because the user interface does not automatically reflect the calculations.

[Next -> Create your BigML account](Create-your-BigML-account)