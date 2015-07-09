## Dashboard Reports  ##

Dashboards or progress reports are used to represent, graphically, the current status and/or historical trends of chosen indicators that serve to give insight into an organisation's performance.  In order to create dashboard reports in IBM Process Designer, measurement points must first be defined on the process model as described in the following tutorial:  <a href="Monitoring_Setup">Monitoring</a>.  Information captured through the measurement points can then be gathered and reported on through the use of Dashboards.


----------


Below are the steps required to create a sample dashboard report:

  1) Complete the tutorial:  <a href="Monitoring_Setup">Monitoring</a>.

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

  8)

  9) 



![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ChartConfig.jpg)

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ExposingChartToPortal.jpg)
![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ChartProcessAppSettings.jpg)
![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ChartPortalDisplay.jpg)



