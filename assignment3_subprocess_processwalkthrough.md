#This page describes the process solution flow with screenshots

[Back to Assignment 3](assignment3)

[Back to Assignment3\_SubProcess](assignment3_SubProcess)

Note: Screenshots of the process will remain same as Assignment 2.

Screenshot of the altered model with subprocess is shown below-

## Process model ##

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/iQFAQew.jpg)


## Subprocess ##

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/Bo6Cd98.jpg)


As seen in the above screenshots, service to get inventory items, browse inventory items activity, and request selected item activity are all encapsulated in a single activity.

This activity containing three other activities is used in the business process model.


##  Monitoring ##

The goal of monitoring this business process will be to determine the duration of the approval process and the rejection process.  The results will be graphically represented through the use of dashboard reports.  Use the <a href="Monitoring_Setup">Monitoring</a> and <a href="Tutorial_Generating_Reports">Dashboard Reports</a> tutorials to configure your business process to support the following monitoring and reporting requirements:

**Process Model**

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/MonitoringProcessModel.jpg)


 2) On the same process diagram as step 1, create a complex business object and name it ReportingData.  Add two parameters called Count (Integer) and Month (String).

  3)  Under toolkits, add the Dashboard dependency.

  4) Create a new Heritage Human Service and create the following variables:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ChartVariablesTutorial.jpg)

  5) On the Human Service, insert a nested service and name it getTutorialReportingData.  It calls the nested service getTutorialReportingData.  This call has an output parameter which is a list of ReportingData.

  6) On the Human Service, insert a new script and name it 'Build Chart Data'.  Add the following code:
<pre><code>tw.local.ChartData={ 
   plots: [
         {
            series:[
                {
                    label: "Request submission results",
                    data: []
                 }
             ]
          }
       ]
  };

var chartData = [];
for (var i=0; i &lt; tw.local.SQLResult.listLength; i++) {
        chartData[i] = {                    
                    "name": "" + tw.local.SQLResult[i].Month,
                    "value": tw.local.SQLResult[i].Count
               };
        }

tw.local.ChartData.plots[0].series[0].data=chartData;
</code></pre>


  7) On the Human Service, insert a coach and name it Dashboard Report.  At this point, the Human Service diagram should look like:<p>
  ![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ChartDiagramTutorial.jpg)
</p>

  8) On the filter menu, within the Coach, enable the Dashboard view.

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/CoachFilter.jpg)

  9) Insert a Chart onto the coach.  Ensure the following configurations are set:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ChartConfig.jpg)


  10) On the overview tab of the Human Heritage Service, expose the Dashboard in the portal as illustrated below:


![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ExposingChartToPortal.jpg)

11)  Select the Process App Setttings dropdown and configure the environment variables as shown below:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ChartProcessAppSettings.jpg)

You are now ready to run the Human service within process designer.  
