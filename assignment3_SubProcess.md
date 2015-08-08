[Back to Assignment 3](assignment3)

# Assignment(3) Part(1) Subprocess #

This part of assignment3 is an extension of assignment2.

## Question ##

The purpose of Part (1) is to use the concept of “Sub-process” to hide the granular details of the process.
The process has three main participants:
store clerk, the manager and the system.

The workflow of the business process:


  * The store clerk browses the list of items that are available in the inventory. (Items seen in inventoryTB should be displayed). The list should contain information about the material number, item description, unit price.
  * Then, he selects only 1 item from the list.
  * Next, he changes the quantity field value of the selected item only (in a separate browser) with information about the user: clerk name and email address.
  * The store clerk finally submits the request to the manager for approval.


### Note: ###
All the above summarized steps should be encapsulated in a single activity.

Use subprocess concepts to encapsulate-
(a) getting inventory items from DB.

(b) displaying the inventory items to the clerk.

(c) Clerk selecting an item from the displayed inventory items list.

(d) Clerk editing the selected item (quantity, adding requestor details) before submitting the request to manager.


  * Once the manager receives the request, he can either approve the order of the selected items or reject it.
  * If the order is approved, the details of the ordered materials are updated in the database. When the order is placed, the manager should be able to view the placed orders. So, the process should contain an activity to display the orders from the database.
  * If the order is not approved by the manager, the process should successfully terminate.
 


### Process Walkthrough ###
[Assignment3 SubProcess Process Walkthrough](assignment3_subprocess_processwalkthrough)


### Related Tutorials ###
[Sub-Processes ](TutorialSubprocesses)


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


 