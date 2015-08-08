## Assignment 3 ##
This assignment targets subprocesses, linked processes, monitoring and dashboard reporting concepts.

The assignment(3) is composed of 3 parts:


**Part(A)**

This involves use of subprocess.

[Assignment3 Part(1) SubProcess](assignment3_SubProcess)

### Related tutorials ###
[Sub-Processes ](TutorialSubprocesses)


**Part(B)**

This involves use of linked process.

[Assignment3 Part(2) Linked Process](assignment3_LinkedProcess)

### Related tutorials ###

[Linked Processes](TutorialLinkedProcess)


**Part(C)**

This involves use of monitoring and dashboard reporting.

[Assignment3 Part(3) Monitoring and Dashboard Reporting](Assignment3_Monitoring_Reporting)

### Related tutorials ###

[Monitoring](Monitoring_Setup)

[Dashboard Reporting](Tutorial_Generating_Reports)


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

 

