## Dashboard Reports  ##

Dashboard or progress reports are used to present, graphically, the current status and/or historical trends of chosen indicators that serve to give insight into an organisation's performance.  In order to create dashboard reports in IBM Process Designer, measurement points must first be defined on the process model as described in 

 

Steps:

1) Create a complex business object and name it ReportingData.  Add two parameters called Count (Integer) and Month (String).
2) Create a new Heritage Human Service
3) Create a nested service with the following parameters which calls the nested service getTutorialReportingData.  This call has an output parameter which is a list of ReportingData.
4) Create a new script and add the following code:

tw.local.ChartData={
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
for (var i=0; i<tw.local.SQLResult.listLength; i++) {
        chartData[i] = {                    
                    "name": "" + tw.local.SQLResult[i].Month,
                    "value": tw.local.SQLResult[i].Count
               };
        }        

tw.local.ChartData.plots[0].series[0].data=chartData; 

5) Under toolkits, add the Dashboard dependency.

6) Create a coach.  


![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ChartVariablesTutorial.jpg)
![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ChartConfig.jpg)
![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ChartDiagramTutorial.jpg)
![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ExposingChartToPortal.jpg)
![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ChartProcessAppSettings.jpg)
![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/ChartPortalDisplay.jpg)



