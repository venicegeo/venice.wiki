This page describes integration tests between different components of Piazza.
#pz-servicecontroller with Gateway
## Prerequisites
### Projects - Clone the following repos 
* pz-gateway
* pz-dispatcher
* pz-jobmanager
* pz-servicecontroller
* kafka-devbox

Follow the instruction in the kafka-devbox to start kafka in a VM.

Download the latest version of mongo db, and run mongo

Use maven to build pz-gateway, pz-dispatcher, pz-jobmanager and pz-servicecontroller.

Make sure the application.properties file for each pz application points to the localhost for kafka and mongo

The first line of each application.properties file specifies the port that is used by the app for its rest service.  Any unused port can be chosen.  But the dispatcher application properties file has to reference the jobmanager's port and the gateway application properties file has to reference the dispatcher's port.  **IMPORTANT** Note the gateway's port.  It will be used by test client to do all the test operations.

Start up the apps in the following order:

1. pz-gateway
2. pz-dispatcher
3. pz-jobmanager
4. pz-service