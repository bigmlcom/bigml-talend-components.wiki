Now it’s time to wire and configure all the components.

You can wire components by right-clicking on the component icon, then selecting the _**Row**_ -> _**Main**_ option in the context menu and finally clicking on the icon of the other component you want to connect, as shown in this picture:

![Connection types - Main Row](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/5_wiring_components/0_wirecomponents_crop.png)

The _**tMap**_ components are special. They don’t have a _**Main**_ output _**Row**_, so you have to create and give a name to a new output clicking on the option **_*New Output* (Main)_**.   

![tMap - Create New Output option](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/5_wiring_components/1_wirecomponents_crop.png)

![tMap - Output name dialog](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/5_wiring_components/2_tmap_outputname_crop.png)

Now, you can wire all the components using the following process: 

First you need to connect the first _**Lead**_ component with the _**tMap_1**_, then the _**tMap_1**_ with _**tBigMLPredict_1**_. In this last connection, the system will ask if you want to get the schema of the target component. You must click on the _**Yes**_ button.

Let’s continue connecting components. Now you need to connect the _**tBigMLPredict_1**_ component with the _**tMap_2**_ and finally _**tMap_2**_ with the last _**Lead**_ component in the canvas.  At this moment, the same question as before will be performed again, and you need to respond _**Yes**_ as you did before.

You can now _**Save**_ the job.

The final picture must look like this:

![All components wired](https://raw.githubusercontent.com/bigmlcom/bigml-talend-components/master/docs/wiki/tutorial_sf_pred_lead_scoring/4_job_deisgn/5_wiring_components/3_allwired_crop.png)


[Next -> Solving the issues with the _Salesforce.com_ components](Solving the issues with the Salesforce.com components)
