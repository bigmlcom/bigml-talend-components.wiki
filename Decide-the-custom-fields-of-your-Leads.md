One of the first things we did was define all the information fields that will help us predict the likelihood of a Lead becoming a new customer **before** making any contact.  

These were all the custom fields identified by us that need to be added to our Leads objects:

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Type</th>
    <th>Options</th>
  </tr>
  <tr>
    <td>Age</td>
    <td>Age of the lead</td>
    <td>List of options</td>
    <td>Until 18<br>Between 19 and 25<br>Between 26 and 30<br>Between 31 and 40<br>Between 41 and 50<br>Between 51 and 65<br>More than 65</td>
  </tr>
  <tr>
    <td>Civil State</td>
    <td>Civil state of the lead</td>
    <td>List of options</td>
    <td>Married<br>Divorced<br>Separated<br>Single<br>Widower<br>Other</td>
  </tr>
  <tr>
    <td>Gender</td>
    <td>Biological sex of the lead</td>
    <td>List of options</td>
    <td>Man<br>Woman</td>
  </tr>
  <tr>
    <td>Studies</td>
    <td>Academic degree</td>
    <td>List of options</td>
    <td>Primary not completed<br>Primary completed<br>High school not completed<br>High school completed<br>University/higher education not completed<br>University/higher education completed<br>Postgraduate not completed<br>Postgraduate completed</td>
  </tr>
  <tr>
    <td>Occupation</td>
    <td>The regular activity of the lead</td>
    <td>List of options</td>
    <td>Retired<br>Worker<br>Self employer<br>Unemployed<br>Student<br>Federal worker<br>Entrepreneur / Employer<br>Other</td>
  </tr>
  <tr>
    <td>Incomes</td>
    <td>The sum of all the wages, salaries, profits, interests payments, rents and other forms of earnings received</td>
    <td>List of options</td>
    <td>Under 25K<br>Between 25K and 50K<br>Between 50K and 100K<br>More tan 100K</td>
  </tr>
  <tr>
    <td>Events Attended</td>
    <td>The number of company events that the lead has attended</td>
    <td>Integer<br></td>
    <td></td>
  </tr>
  <tr>
    <td>Has Bought</td>
    <td>Inform if the lead bought did not buy our product. This field will be used to train/test our predictive models<br></td>
    <td>Boolean</td>
    <td></td>
  </tr>
  <tr>
    <td>Is Potential Customer</td>
    <td>This is the field we will use to hold the BigML prediction value</td>
    <td>Boolean</td>
    <td></td>
  </tr>
  <tr>
    <td>Prediction confidence</td>
    <td>This is the field we will use to show confidence for the prediction</td>
    <td>Double</td>
    <td>A number between 0 and 100, where greater values represents higher levels of effectiveness of the prediction</td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>This field will be the numerical representation of how good a lead is</td>
    <td>Integer</td>
    <td>A value of 0 will represents the high priority Leads. Conversely, a value of 5 will flag the low priority Leads.</td>
  </tr>
  <tr>
    <td>Priority Indicator</td>
    <td>This field will graphically indicate how good a lead is a visual indicator</td>
    <td>Image</td>
    <td>- Green bar for potential customers.<br>- Red bar for non potential customers.<br><br>The bar longitude will depends on the value of the confidence of the prediction.</td>
  </tr>
</table>

We can distinguish three types of fields in this table:

* **Input fields** (_Age, Civil State, Gender, Studies, Occupation, Incomes, Events Attended_): these fields will hold the information we have about each Lead. These are also the fields we will use as inputs for our prediction requests.
* **Fact field** (_Has Bought_): this is the _**Has Bought**_ field, which is the field that our team will use to inform if a Lead became a new customer or not (a fact). This field will be used to train and evaluate our predictions model in BigML.
* **Output fields** (_Is Potential Customer, Prediction Confidence, Priority, Priority Indicator_): the _Is Potential Customer_ field is the target field of our predictions requests.  This is the value we want to predict to help us score the new leads we are entering in Salesforce, thereby allowing us to organize our lead qualifications. The _Prediction Confidence_ field, as its name suggests, is informing us how reliable the predicted value is. The other output fields are operations that we are going to make over the predicted values to allow a more user-friendly representation of the results. 

In this example we are using discrete fields for almost all the fields of our Leads.  The reason for this is that we wanted to simplify the data model as much as possible in order to make it easier to create the predictive model in BigML.

As you may know, one of the most complex and time consuming tasks when building predictive models is to prepare the data in the best way possible in order to obtain optimal results from the model. A good representation of the data and the best selection of features will determine how useful our model will be, and will impact the accuracy of its predictions.  

Fortunately, the model we have defined here for our Leads does not require any kind of transformation, making the creation of our predictive models an easier task.


[Next -> How to set up the custom fields for Leads in Salesforce.com](https://github.com/bigmlcom/bigml-talend-components/wiki/How-to-set-up-the-custom-fields-for-Leads-in-Salesforce.com)