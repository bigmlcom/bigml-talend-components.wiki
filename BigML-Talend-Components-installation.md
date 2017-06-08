Once we have installed Talend Open Studio, it’s time to install the BigML components into Talend.

1. As the first step, you need to create a folder into your local filesystem to store the BigML custom components. I generally create a folder named _**talend_components**_ inside my Home directory, but the choice is up to you.
2. Download from this [link](https://github.com/bigmlcom/bigml-talend-components/tree/master/dist) the ZIP file where BigML components are packaged. Unzip it in the folder you just created. When you have unpacked it, inside you will see a subfolder with the name of each Talend component (e.g.,  _**tBigMLPredict**_). 

    ![The contents of the talend_components folder after the ZIP file is unziped](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/install_bigml_components/0_talend_components_folder.png)

3. Return to the Talend Open Studio window and create a new project named **BigML Test Job** for testing purposes by filling the input field _**Create a New Project**_ and clicking on the _**Create**_ button.

    ![New project screen](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/install_bigml_components/0_createproject.png)

4. A dialog window, named _**New Project**_, will open, asking you to confirm the properties of the new project. You can then fill the description field and click the _**Finish**_ button.

    ![Create project screen](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/install_bigml_components/1_createproject_details.png)

5. Now, the new project appears in the list of available projects. Select the _**BigML_Test_Job**_ project and click on the _**Open**_ button.

    ![Open project screen](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/install_bigml_components/2_openproject.png)

6. A screen requesting some personal data in order to create a TalendForge account will open; you can skip this step by clicking on the _**Skip**_ button.

    ![TalendForge account screen](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/install_bigml_components/3_talendforge.png)

7. The welcome page will show up and you can now click the _**Start now!**_ button.

    ![Wellcome page](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/install_bigml_components/4_welcomepage.png)

8. The standard perspective will show up:

    ![Standard perspective screen](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/install_bigml_components/5_standardperspective.png)

9. Open Talend Open Studio preferences from menu _**Windows**_ -> _**Preferences**_. You’ll see two sections: _Talend_ and _Talend Component Design_.

    ![Window Preferences screen](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/install_bigml_components/6_windowpreferences.png)

10. In the _**Talend**_ tab, locate the _**User component folder**_ field and fill it with the path of the folder you made at the first step. This is the directory that Talend will use at startup to search for custom components to add to the _**Palette**_.

    ![Components folder screen](https://github.com/bigmlcom/bigml-talend-components/blob/master/docs/wiki/install_bigml_components/7_componentsfolder.png)

11. Push _**Ok**_ to apply these new preferences and all the components you put on the folder at Step 1 will be automatically compiled and deployed to the _**Palette**_. If not, you will need to restart Talend. 

You now have everything installed and configured and are ready to implement your integration jobs!

[Next -> Design the job in Talend Open Studio](Design-the-job-in-Talend-Open-Studio)
