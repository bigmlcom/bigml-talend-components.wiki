Once you’ve activated your BigML account you will see the Sources page in your BigML dashboard, which will include some source examples that BigML has provided for you. There’s no need to work on them now, but you can perform some experiments with them later to bolster your BigML skills. 

![Sources page](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/3_bigml_model/0_sourcespage.png)

Next we will start to build our predictive model for future sales  leads.

> **What's a source?**. A source is the foundation that BigML uses to access your data. For now, only flat files (typically .csv or .arff) are permitted through the web console. You can upload these files to BigML in a variety of ways, including directly from your desktop, or by pointing a URL pointing to your file in a S3 bucket in Amazon AWS or another cloud, or through integration with a Dropbox account.  

For this example, we have created a CSV file for you that contains all of the company lead history from Salesforce.com. You can download this sample CSV file from [this link](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/3_bigml_model/historicaldata.csv).

When you open the file, you will see the profile information of 2965 leads, with the last column named _**Has bought**_. This is the key column where we get information on whether or not the lead converted into a customer.

![CVS file contents](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/3_bigml_model/1_csvfilecontents.png)

Next, you’ll want to upload the file to BigML. To do that you only need to click the button ![Create Source icon](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/3_bigml_model/2_createsource_icon.png) that appears on the right side of the Sources page and then locate your file.  Alternatively, you can drag and drop the file from your desktop directly into the BigML interface, or you can even use the “create a source from a URL” option and copy/paste the link provided above.  

Once finished, our new _**Source**_ will appear on top of the list of sources.

![Source ready](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/3_bigml_model/4_sourceready.png)

Once your Source is in BigML, we need to prepare the _**Dataset**_ that BigML will use to create the predictive model.

_**Sources**_ in BigML are the raw data that you have imported, without any kind of processing. From one Source you can create an unlimited number of _**Datasets**_, which are transformed raw data ready to be used by BigML’s Machine Learning algorithms.  

You can create a _**Dataset**_ in several ways (including selecting or deselecting fields), but in this case we are going to use the _**1-Click Dataset**_ feature. You will find this option in the menu that appears when you click on the ![Open menu actions icon](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/3_bigml_model/5_popupmenu_icon.png) icon that appears near the source name when we move the mouse over the row of the table where the source is located.

![1-Click Dataset](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/3_bigml_model/6_oneclickdataser.png)

This action will generate your _**Dataset**_ automatically. A new screen showing the properties of the new _**Dataset**_ will be shown. This screen is really amazing, because it is already giving valuable information about the distribution of the data in each field, using intuitive histograms.

![Dataset details](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/3_bigml_model/7_dataset.png)

The Target icon ![Target icon](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/3_bigml_model/8_targetfield_icon.png) is marking the field of your model that you want to predict. By default, BigML chooses the last field in the _**Dataset**_ as your Target, which for this example is the correct choice.  As such, you should leave the default selection.

As our _**Dataset**_ doesn’t require any kind of transformation we can go ahead and generate the predictive model. 

BigML has a very powerful feature, which is to create an _**Ensemble**_ which in essence generates multiple predictive models using different learning algorithms in order to allow a better predictive performance. Amazing right?

You can quickly do this by using the _**1-Click Ensemble**_ option from the menu that opens when you move the mouse over the  ![Generate Ensemble icon](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/3_bigml_model/9a_generateensemble_icon.png) icon.

![1-Click Ensemble menu option](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/3_bigml_model/9b_generateensemble_option.png)

> _**Testing your model’s accuracy**_. As an aside to this tutorial, I want to note that assessing your model’s performance is always important to do.  While in this tutorial we are using the entire original **Dataset** as the training **Dataset** for the model, we can also use BigML to generate 2 datasets from the original for the purpose of testing your model. We can create one dataset to train/generate the models (80% of the original dataset) and other to test the models later (20% of the original dataset). We can create the two datasets by simply clicking on the **1-Click Training | Test** option. After creating your model or ensemble with BigML, you can evaluate it through just another click.  In general you will find a lot of valuable things as you play around in BigML’s interface.

When the _**Ensemble**_ has been created, a new screen will show up listing 10 predictive models that BigML has generated for you. If you didn’t change the data inside the original CSV file, your models will be the same as these: 

![Ensemble code](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/tutorial_sf_pred_lead_scoring/3_bigml_model/10_ensemblecode.png)

Hold the _**Ensemble Id**_ in a safe place as you are going to need it later as a reference to the predictive model that you will use to make predictions.

My _**Ensemble Id**_ is: _**5420ac9c99fca47ac4001149**_ (as shown above)

_**But be careful, your Ensemble ID will be different than mine!**_


[Next -> Talend Open Studio Installation](Talend Open Studio Installation)