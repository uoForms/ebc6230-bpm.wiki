[Back to Assignment 3 Part (C) - Monitoring](Assignment3_Monitoring_Reporting)

##  Monitoring ##

The goal of monitoring the Assignment(3) Part(A) business process will be to determine the duration of the approval process and the rejection process.  The results will be graphically represented through the use of dashboard reports.  Use the <a href="Monitoring_Setup">Monitoring</a> and <a href="Tutorial_Generating_Reports">Dashboard Reports</a> tutorials to configure your business process to support the following monitoring and reporting requirements:

**Process Model**

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/MonitoringProcessModel.jpg)


 1) Create a complex business object and name it AverageDurations.  Add two parameters called approved (decimal) and rejected (decimal).

 2) Retrieve the average durations for accepted and rejected orders using: 

        WSDL URI: https://bpm2.site.uottawa.ca:9443/teamworks/webservices/AWS/Assignments.tws?WSDL

        Operation: getAverageDurations()

        Output parameter: List of AverageDurations 


 3) Follow the tutorial [Generating Reports](https://github.com/uoForms/ebc6230-bpm/wiki/Tutorial_Generating_Reports) to create an out-of-the-box report. It takes only 10 minutes and you will see the bar chart!

![Quickforms Diagram](https://cloud.githubusercontent.com/assets/8948082/13763237/1d246d3c-ea1b-11e5-9f36-1d0d0d884ed6.png)