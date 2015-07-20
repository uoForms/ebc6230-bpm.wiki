# Introduction #

Business process monitoring is real-time tracking of an activity or set of activities linked together that serve to accomplish specific organisational goals.  Monitoring is an important tool that allows organisations to measure and analyse process performance.  In doing so, process problems can be identified and steps can be taken towards improving the speed, quality and efficiency of an enterprise's business processes.
  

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

**Step 6**: The next step is to create a timing interval that will capture the duration of time that elapses between the two tracking events (i.e. BP_Start and BP_End) when the process is executed.  As shown below, create a new timing by selecting timing interval under the Performance option.  Name it TI_Student(x):

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/CreateTimeInterval.jpg)

Once created, under Start Points, select add and select BP_Start as the start of your timing interval.  This step is shown below:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/TI_Start.jpg)

Repeat this step for the End Points but this time, select BP_End.  The time interval should now look like:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/TI_End.jpg)

**Step 7**: The final step is the upload the tracking definitions that were just created to the database.  This is accomplished by selecting File/Upload Tracking Definitions as illustrated below:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/UpdateTrackingDefs.jpg)
















