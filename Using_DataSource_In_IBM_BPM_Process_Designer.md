## Using the created Data Source in Process Designer ##

## Prior Steps: ##
Please see the related tutorials below.

Once these two above steps are performed and Data Source is ready to be used, following steps are to be followed to test the jdbc connection created in (2)


(a)	Create a General System Service. This option is available under Implementation


![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/sz8eXFu.jpg)



![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/IDGw2yD.jpg)



![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/XqYtZED.jpg)




(b)	Drag ‘SQL Execute Statement’ which is seen under ‘Implementation’ listed under ‘ToolKits’. Connect using flowlines




![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/F2q1Isv.jpg)


![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/RcErUR4.jpg)




(C) Make the necessary changes as seen below, under the propert section’s Data Mapping:

Sql: "Select getdate()";

Return Type: "XMLElement"

DataSourceName:"jdbc/bpmtest"


Create variables suitably:


![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/G29JQ5Z.jpg)


Initialize the String value to map properly with the XMLElement.

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/fm3Qpjc.png)

Map this result XMLElement variable in the Propery section as seen below:



![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/wsQr4iL.jpg)



(c)	Run the process in the debug mode to step through the code: Select ‘Debug’ option which is right next to the ‘Run’ button as seen in the above screenshot.


![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/aUdpc2f.jpg)



Click on StepOver to traverse to the result:

![Quickforms Diagram](https://github.com/uoForms/ebc6230-bpm/wiki/images/eYa5ulV.jpg)



With the above result, we can confirm that the connection to the DB is successfully established.