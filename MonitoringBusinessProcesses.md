# Monitoring Business Processes

Once a business process has been created, there is often an interest in determining how the modeled process is performing and how improvements can be achieved.  An effective method of gaining insight into business process performance is through visualisation methods.  This can be achieved through the creation of reports and dashboards.     

Reports and dashboards require information to be captured during the execution of a business process so that it can later be used for reporting purposes.  There are two methods through which information can be captured:   
1) **Auto-tracking**: When auto-tracking is enabled, key performance data is captured at the beginning and 
end of each activity in the business process, automatically.  Refer to diagram below that illustrates how auto-tracking is enabled.



Monitoring events can be added to Business Process Diagrams (BPD) for tracking purposes or to capture information used in the generation of reports.  These events do not interfere with the execution of the processes defined in the process model.

There are two types of monitoring events: built-in auto-tracking events and user-defined custom tracking events.  The assignments will focus on user-defined events which are emitted when process flows pass through intermediate tracking nodes.  These nodes are inserted onto BPDs at design time.

Below is an example of intermediate tracking nodes.  In this case, the time required to complete the approval of a request is being tracked.  The information will subsequently be used to generate custom reports.

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/IntermediateTrackingNode.jpg)


# Timing Intervals #

Timing intervals are used to analyze the amount of time that elapses between certain steps in a business process.  Tracking events are added to the BPD and then timing intervals are created to capture the duration between the defined start and end points. 

Below is an example of a timing interval:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/TimingInterval.jpg)


# Tracking Groups #

Tracking groups are used to store tracking events for a timing interval.  Tracking groups allow greater control over tracked data and tracking events which is useful in the generation of custom reports.

Below is an example of a tracking group:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/TrackingGroup.jpg)



## Useful video demonstrating the concepts of tracking groups and timing intervals ##

https://www.youtube.com/watch?v=geonKph0jhI

