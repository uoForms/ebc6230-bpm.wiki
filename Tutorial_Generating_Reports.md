## Dashboard Reports  ##

Dashboards or progress reports are used to represent, graphically, the current status and/or historical trends of chosen indicators that serve to give insight into an organisation's performance.  There are two methods that can be used to generate dashboard reports in IBM Process Designer.  
  * The first is through configuration settings that expose the business process model execution results to the Portal.  This is functionality that is built into the tool and no customisation is necessary.  The steps required to configure the built in reports can be found in the <a href="https://github.com/uoForms/ebc6230-bpm/wiki/Tutorial_Generating_Reports#Box"> Out of the Box </a> section of this Tutorial.
  * The second is through customisation.  This method requires that measurement points be defined on the process model.  These serve to capture custom information used to generate reports.  The steps required to capture custom information are described in the following tutorial:  <a href="Monitoring_Setup">Monitoring</a>.  The <a href="https://github.com/uoForms/ebc6230-bpm/wiki/Tutorial_Generating_Reports#Custom"> Custom Reports </a> section of this Tutorial explains how to create custom reports that can be exposed through the Portal.


----------
<a name="Box"> </a>
### Out of the Box Reports ###

Below are the steps required to leverage the out of the box dashboard reports that are exposed through the Portal: 
  
  1) Select the business process model you wish to expose to the portal:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/SelectProcess.jpg)


On the overview tab, select which users will be able to view the dashboard report through the Portal.  This is accomplished by configuring the "Expose Performance Metrics" setting as seen below:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ExposingBP.jpg)


  2) Log into the Portal as Manager (or the user you selected to have access to view the dashboard reports in step 1 under "Expose Performance Metrics"). Select Process Performance tab and you will see the business process you have exposed in step 1:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/PerfDashboard.jpg)


  3) Clicking on the name of the business process will generate a process performance dashboard report.  This report is a summary of the process instances that have been executed.

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/OutOfBoxReport2.jpg)


----------
<a name="Custom"> </a>
### Custom Reports ###

Custom reports allow the user to capture information that is tailored to the metrics that are of interest to the organisation.  These types of metrics are not available out of the box.  As an example, below are the steps required to create a sample dashboard report that will return the total number of orders submitted per month:

  1) Complete the tutorial:  <a href="Monitoring_Setup">Monitoring</a>.

  2) On the same process diagram as step 1, create a complex business object and name it ReportingData.  Add two parameters called count (Integer) and month (String).

  3)  Under toolkits, add the Dashboard dependency.

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ToolKit.jpg)

  4) Create a new Heritage Human Service and create the following variables:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ChartVariablesTutorial.jpg)

  5) Create an integration service which returns the total number of orders submitted per month using:

        WSDL URI: https://bpm2.site.uottawa.ca:9443/teamworks/webservices/AWS/Assignments.tws?WSDL

        Operation: getTutorialReportingData()

        Output parameter: List of ReportingData
        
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
                    "name": "" + tw.local.SQLResult[i].month,
                    "value": tw.local.SQLResult[i].count
               };
        }

tw.local.ChartData.plots[0].series[0].data=chartData;
</code></pre>


The script should now look like:

 ![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/BuildChartData.jpg)
</p>



  7) On the Human Service, insert a coach and name it Dashboard Report.  At this point, the Human Service diagram should look like:<p>
  ![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ChartDiagramTutorial.jpg)
</p>

  8) On the filter menu, within the Coach, enable the Dashboard view.

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/Dashboard.jpg)
![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/CoachFilter.jpg)

  9) Insert a Chart onto the coach.  Ensure the following configurations are set:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ChartConfig.jpg)

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/CoachConfig1.jpg)

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/CoachConfig2.jpg)

where 
a) plotType=Vertical Bar Plot
b) displayhorizontalAxis is checked
c) horizontalAxisTitle = Month
d) displayVerticalAxis is checked
e) verticalAxisTitle = Total



  10) On the overview tab of the Human Heritage Service, select the following configurations in order to expose the Dashboard in the portal:

Expose to:
![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/OverviewConfig1.jpg)

Expose as:
![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/OverviewConfig2.jpg)

Your Human Heritage Service should now look like this:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/OverviewTabHeritageInterface.jpg)

11)  Select the Process App Setttings dropdown and configure the environment variables as shown below:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ProcessApp.jpg)

Key:JNDI_PerformanceDB
Default: jdbc/PerformanceDB
Development: jdbc/PerformanceDB

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ChartProcessAppSettings.jpg)

You are now ready to run the Human service within process designer.  




## Viewing the Custom Dashboard in the Portal

Another option is to view the Dashboard in the Portal.  Login to the Portal and select the "+" sign on the top menu bar then select your Dashboard.

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ChartPortalDisplay2.jpg)


The Dashboard report should look something like:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/FinalChart.jpg)

