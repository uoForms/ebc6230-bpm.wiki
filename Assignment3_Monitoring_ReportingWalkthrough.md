[Back to Assignment 3](assignment3)

[Back to Assignment3\_Monitoring and Dashboard Reporting](Assignment3_Monitoring_Reporting)

##  Monitoring ##

The goal of monitoring the assignment(3) Part(1) business process will be to determine the duration of the approval process and the rejection process.  The results will be graphically represented through the use of dashboard reports.  Use the <a href="Monitoring_Setup">Monitoring</a> and <a href="Tutorial_Generating_Reports">Dashboard Reports</a> tutorials to configure your business process to support the following monitoring and reporting requirements:

**Process Model**

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/MonitoringProcessModel.jpg)


 1) Create a complex business object and name it AverageDurations.  Add two parameters called approved (decimal) and rejected (decimal).

 2) Retrieve the average durations for accepted and rejected orders using: 

        WSDL URI: https://bpm2.site.uottawa.ca:9443/teamworks/webservices/AWS/Assignments.tws?WSDL

        Operation: getAverageDurations()

        Output parameter: List of AverageDurations 


 3) On the Human Service, the script 'Build Chart Data' needs to have the following code inserted:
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
 chartData[0] = {                    
                    "name": "" + "Approved",
                    "value": tw.local.SQLResultSet[0].approved
               };
               
  chartData[1] = {                    
                  "name": "" + "Rejected",
                  "value": tw.local.SQLResultSet[0].rejected
               };   
      
      
tw.local.ChartData.plots[0].series[0].data=chartData; 
</code></pre>

-----------------------------

The dashboard report is illustrated below:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/SubmissionDurations.jpg)
