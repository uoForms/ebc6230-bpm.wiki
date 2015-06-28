# Introduction #

This tutorial will go through the steps required to configure a custom monitoring solution that will track the time required to fill out a form and view the submitted information.

## Tutorial ##

**Step 1**: The first steps are to create a simple BPD that contains a coach for inputting data and a coach for viewing the submitted data.  The high level BPD is shown below:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/SimpleProcess.jpg)

The coach for collecting data inputs is shown below:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/sMYcUIA.jpg)

The coach for viewing the inputted data is shown below:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/svBhegc.jpg)


**Step 2**: The next step is to enable auto-tracking so that the information being captured when the BPD is executed is stored to the database.  The screenshot below depicts how to enable auto-tracking:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/AutoTracking.jpg)


**Step 3**: The next step is to create intermediate tracking events that will capture custom performance data.  Two tracking evente will be inserted into the BPD in order to capture the time required to complete the process.  The steps required to create an intermediate tracking node is shown below:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/TrackingEvent.jpg)

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/CreateTrackingEvent.jpg)

**Step 4**: Once the tracking event is created, it needs to be associated with a tracking group.  As shown below, a new tracking group can be created from the Implementation section of the tracking event.  Select new beside the tracking group and name it TG_Student(x) - please use your assigned student number for this course.  Once you click Finish, the tracking group will be created and will have been associated with the tracking event.

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/NewTrackingGroup.jpg)

**Step 5**: Repeat the steps in order to create the second tracking event that will mark the end of the process.  This time, instead of creating a new tracking group, select the tracking group that was just created in order to associate it with the tracking event.  The BPD should now look like:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/FinalBPD.jpg)

**Step 6**: The next step is to create a timing interval that will capture the duration of time that elapses between the two tracking events (i.e. BP_Start and BP_End) when the process is executed.  












## Tutorial to create and use timer event ##
Let us assume a scenario, where in the student fills in a form and submits it to the department for review.

we will alter this process to put a wait between the student submitting the form and faculty receiving the form. In other words, the process is now going to be lie this-

> (a) Student fills a form and submits
> (b) The timer begin, which will tick for 10 minutes. Once the 10 minutes is complete, the filled form is made available to the faculty.
> (c) The faculty receives the submitted form after 10 minutes of submission and views the details.



Step 1: Create a user interface/human coach for the student as seen in the below screenshot:
![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/HzEhyOq.jpg)

Step 2: Create a user interface/human coach for the faculty as shown in the screenshot
![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/65dRMIb.jpg)

Step 3: Create a Business model as shown in the following screenshot
![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/M3qtoKd.jpg)

add an activity in the student lane and attach the human service created in Step1.

add an activity in the Faculty lane and attach the human service created in step2.

Drag and drop intermediate activity from the palette seen on the right hand side of the process screen.
In the 'Implementation' section of this intermediate activity, Change the type to 'Timer Event'.

set the timer properties.
as seen in the below screenshot, I'm saying the timer is going to start after the submitDetails activity and runs for a minute.
