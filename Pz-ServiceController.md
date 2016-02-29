##### Table of Contents  
[Overview](#overview)  
[How to Use](#how-to-use)         
[Prerequisites](#prerequisites)
[Building the Source](#building-the-source)  
[Running the ServiceController](#running-the-servicecontroller)  
[Running with the Discover Service](#running-with-the-discover-service)  
[Debugging](#debugging)  
[Getting Started With the REST API](#getting-started-with-the-rest-api)  
[Registering a Service](#registering-a-service)  
[Executing a Service](#executing-a-service)  
[Another Example - 
Coordinate Conversion Service Example](#coordinate-conversion-example)  
[The PZ-Gateway - Submitting User Service requests](#submitting-user-service-requests)  
[PZ-Gateway - Registering a Service](#registering-a-service-via-the-gateway)

<a name="headers"/>
# Overview
The Piazza Core ServiceController manages and executes web services external to the Piazza core architecture (User Services).  It provides a REST API allowing developers to perform web service management activities.  The ServiceController also listens to Kafka topics dispatched from the Piazza Core Dispatcher, responds and handles web service management and execution Kafka messages.  Using the ServiceController, developers can:

1. Register web services for search/discovery (See pz-search for details)
2. Update information on the web service (e.g. URL, name, version and other metadata)
3. Remove a web service from the registry
4. View details about registered web services
5. Execute a registered web service

# How to Use

## Prerequisites
The ServiceContoller, version 1.0, uses the following to build and run:

1. Java Development Kit 1.8 (http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
2. Maven
3. MongoDB
4. *Oracle VM VirtualBox (for running the ServiceController on individual VMs)
5. *Vagrant 
6. **[[UUID Generator|Pz-UuidGen]]
7. **[[Logger|Pz-Logger]]
8. **[[Alerter|Pz-Alerter]]
9. **[[Discover|Pz-Discover]]
10. **[[Kafka|Pz-Kafka]]
11. **[[Gateway/Dispatch/JobManager|Pz-Gateway]]

_* Software needed to use Vagrant to standup a mock Piazza Core cluster_

_**These services are part of the Piazza Core. When these services are not available, the ServiceController defaults to standalone behavior._
## Obtaining the ServiceController
The repo containing the ServiceController is located in github at the following location: https://github.com/venicegeo/pz-servicecontroller
Clone this repo to obtain the latest copy.  The ServiceController can be built and run standalone or from within predefined virtual machines using Vagrant.

## Building the Source
Before using the ServiceController, decide whether you want to run the ServiceController with supporting Piazza Core Services and VirtualBox VMs (with MongoDB, Kafka, etc..), or if you want to run the ServiceController standalone.

### Standalone Option
To build the ServiceController, run   
 _mvn clean install_ from the _**mainServiceController**_ directory.  
This will build the ServiceController and produce an executable jar which is placed in the **mainServiceController/target** directory.  

The name of the jar will be **_piazzaServiceController-(version number).BUILD-SNAPSHOT.jar_**.

### Vagrant
Start up a Windows PowerShell **as administrator**.  Navigate to the mainServiceController/conf directory.  Issue the command **Vagrant up**. This command will create the serviceregistry and serviceregistrydb VMs. 

##Running the ServiceController
The ServiceController is a Spring Boot application and can be run directly from the command line.
It uses an _**application.properties**_ file which contains port, hostname, database name and other information used by the ServiceController.  When the Piazza Discover Service is not available, the Service Controller utilizes information in the application.properties file to connect to supporting services.

_**application.properties**_ files are located in the mainServiceController/conf directory.  To run the ServiceController, locally, you have to choose _**application-local.properties**_ and place it in the location that the ServiceController is started from, in the _src/main/resources_ directory or in the classpath used by the ServiceController.  

When the Piazza [[Discover|Pz-Discover]] service is running and the location/api is specified in the application.properties file, the ServiceController uses the values registered in the Discover service to communicate with things such as Kafka, MongoDB and other Piazza Core Services.
   

**Values provided by the Discover service supersede values defined in the application.properties file. **   

````
server.port=8082  
servicecontroller.host=localhost
kafka.group=Test_Group
mongo.db.name=Piazza
mongo.db.collection.name=Services
core.discoverapi=/api/v1/resources
core.discoverservice=pz-discover.cf.piazzageo.io
core.db=/mongodb
core.kafka=/kafka
core.uuid=/pz-uuidgen
core.logger=/pz-logger
log4j.category.org.springframework=ERROR
logging.level.org.venice.piazza.servicecontroller=INFO
logging.level.org.springframework.web=INFO
endpoints.shutdown.enabled=true

# Values overwritten by pz-discover if not up then these are the defaults
core.uuidservice=localhost:12340/uuid
core.logservice=localhost:12341/log
kafka.host=localhost
kafka.port=9092
mongo.host=localhost
mongo.port=27017
````




To run the ServiceController from the _**mainServiceController/conf**_ directory, run the following command:

_> java –jar <path to the location of the servicecontroller.jar>/ piazzaServiceController-(version number).BUILD-SNAPSHOT.jar_

This will run the ServiceController, after initializing, the following message will be displayed:

`_o.v.p.servicecontroller.Application : Started Application in 8.994 seconds (JVM running for 9.658)_`

### Running with the Discover Service
For the ServiceController to be aware of where the Discover is located, the ServiceController has to be run by setting the _**core.discoverservice**_ property and _**core.discoverapi**_ property.  The _mainServiceController/conf_ directory contains the _**application-cf.properties**_ file which has these properties set to use the Discover service.


### Debugging
The ServiceController provides logging messages at an **INFO** level displaying informational messages that highlight the progress of the application at coarse-grained level.  To debug, the ServiceController, run the ServiceController specifying the _logging.level.org.venice.piazza.servicecontroller_ property as **DEBUG**

_>java -jar -Dlogging.level.org.venice.piazza.servicecontroller=DEBUG piazzaServiceController-(version number).BUILD-SNAPSHOT.jar_  

When the Piazza core [[Logger|Pz-Logger]] service is available, the ServiceController uses it to log additional messages.

## Getting Started With the REST API
The ServiceController comes with some sample services to help with getting started with using the ServiceController API.  

| Jumpstart Service | Description | Example URL |
|-----------------|:----------|:---|
| toLower | Converts a string to lowercase. **POST** method | http://pz-servicecontroller.cf.piazzageo.io/jumpstart/string/toLower?aString=testing |
| toUpper | Converts a string to uppercase. **POST** method | http://pz-servicecontroller.cf.piazzageo.io/jumpstart/string/toUpper?aString=testing |
| convert | Converts a string to UPPER or LOWER case.  **POST** method | http://pz-servicecontroller.cf.piazzageo.io/jumpstart/string/convert { "theString":"testing", "conversionType":"UPPER"} |
| moviequotewelcome | Takes an optional name as a parameter and provides a movie quote greeting to ServiceController users.  **GET** method | http://pz-servicecontroller.cf.piazzageo.io/jumpstart/moviequotewelcome?name=Marge or http://pz-servicecontroller.cf.piazzageo.io/jumpstart/moviequotewelcome |

To become familiar with the ServiceController, use data transfer tools such as **cURL** or UI data transfer tools such as **Postman** ( https://www.getpostman.com/) to interact with the ServiceController REST API.

The ServiceController leverages Java object definitions defined the pz-jobcommon github repo (https://github.com/venicegeo/pz-jobcommon/tree/master/src/main/java/model/job/metadata) as definitions of the JSON used in the ServiceController REST API.

Piazza Core Resources are represented as _**ResourceMetadata**_ within the Piazza Core.

### Registering a Service
Before the ServiceController can manage a service, the service has to be registered. To do this, utilize the ServiceController's _**registerService**_ service passing in ResourceMetadata JSON.  As of now, there are no mandatory fields, but at a bare minimum register enough information so that other developers can discover and use the service.

Below is an example of how to register a web service that uses the **POST** method.  This example registers the toLower Service  

````
http://pz-servicecontroller.cf.piazzageo.io/servicecontroller/registerService  
{  
   "name":"The toLower Service",  
  "description":"Service to convert string to lower case",  
  "url":"http://pz-servicecontroller.cf.piazzageo.io/jumpstart/string/toLower",  
  "method":"POST",  
  "params": ["aString"],  
  "responseMimeType":"application/json"  
}
````
The response from the ServiceController will be a JSON message providing the ResourceID for the toLower Resource.  
````
{"resourceId":"123-345-456846434418332"}
````
_Once registered, users, should utilize the ResourceID to perform any functions on the registered service._

_**A response of {"resourceId":""} means that the service was not properly registered within the ServiceController.  Be sure MongoDB and other required software is up and running.**_

To register a service that uses the **POST** method requiring JSON as the RequestBody, send the following payload to the registerService:

````
{
  "name":"String conversion service",
  "description":"Service to convert strings to upper/lower case",
  "url":"http://pz-servicecontroller.cf.piazzageo.io/jumpstart/convert",
  "method":"POST",
  "requestMimeType":"application/json",
  "responseMimeType":"application/json"
}
````

To register a service that uses the **GET** example, the process is the same but be sure to specify **GET** as the method.
````
{  
  "name":"Movie Quote Welcome",  
  "description":"A web service that welcomes you to pz-servicecontroller",  
  "url":"http://pz-servicecontroller.cf.piazzageo.io/jumpstart/moviequotewelcome",  
  "method":"GET",  
  "responseMimeType":"application/json"  
}
````
#### Registering a service with JSON parameter
To register a service that uses **POST** and takes JSON in the RequestBody use the following ResourceMetadata Message
````
{
  "name":"Convert",
  "description":"Service to convert string to uppercase",
  "url":"http://pz-servicecontroller.cf.piazzageo.io/jumpstart/string/convert",
  "method":"POST",
  "params": [""],
  "requestMimeType":"application/json"
}
````


### Executing a Service

To execute a service, utilize the ServiceControllers _**executeService**_ API.  Below is an example of how to execute the toLower service that was registered in the previous section.

````
http://pz-servicecontroller.cf.piazzageo.io/servicecontroller/executeService
{  
    "resourceId":"123-345-456846434418332",  
    "dataInput":"",  
    "dataInputs": {"aString":"it is Raining toDay."}  
}
````
The response will be:  
````
<200 OK,{"result":"it is raining today."},{Server=[Apache-Coyote/1.1], Content-Type=[application/json;charset=UTF-8], Content-Length=[33], Date=[Tue, 19 Jan 2016 13:27:33 GMT]}>
````

Executing the _moviequotewelcome_ previously registered would be done as follows:
````
{  
    "resourceId":"123-345-456512228452882",  
    "dataInput":"",  
    "dataInputs": {"name":"Marge"}  
}  
````
The response will be:
````
<200 OK,{"message":"I'm Ron Burgandyyyy?

HELLO Marge!!!!
Welcome to the piazza pz-servicecontroller!
Details on using pz-servicecontrollers are located on the github venice wiki!
"},{Server=[Apache-Coyote/1.1], Content-Type=[application/json;charset=UTF-8], Content-Length=[140], Date=[Tue, 19 Jan 2016 13:31:17 GMT]}>

````

####Executing a Service Sending JSON
To execute the convert service, do the following:

````
http://pz-servicecontroller.cf.piazzageo.io/servicecontroller/executeService
{
    "resourceId":"123-345-456799320777822",
    "dataInput":"{\"theString\":\"MARGE test\", \"conversionType\":\"UPPER\"}",
    "dataInputs": {}
}
````
### Coordinate Conversion Example
A coordinate conversion is an external service which allows users to convert geospatial coordinates.  To call this service directly, users of the service would formulate requests as depicted below:
````
http://pzsvc-coordinate-conversion.cf.piazzageo.io/location/convert?123456N 1234556W
http://pzsvc-coordinate-conversion.cf.piazzageo.io/location/convert?Benghazi
````
To register this service using the ServiceController API, send the following JSON:

````
http://pz-servicecontroller.cf.piazzageo.io/servicecontroller/registerService  
{
  "name":"Coordinate Conversion",  
  "description":"Read and convert various types of geospatial location formats.",  
  "url":"http://pzsvc-coordinate-conversion.cf.piazzageo.io/location/convert",  
  "method":"GET",  
  "params": [],  
  "responseMimeType":"application/json"  
}
````
A response should be sent back with the resourceId.

````
{"resourceId":"2cef8efc-a142-4426-9560-ba52d7c393cf"}
````
Once registered, to execute this service, perform the following specifying a Lat/Lon or Country:
````
http://pz-servicecontroller.cf.piazzageo.io/servicecontroller/executeService
{
    "resourceId":"123-345-456219997146132",
    "dataInput":"123456N 1234556W",
    "dataInputs": {}
}
or 
{
    "resourceId":"2cef8efc-a142-4426-9560-ba52d7c393cf",
    "dataInput":"Benghazi",
    "dataInputs": {}
}
````
The ServiceController will respond with a json message sent from the service:
````
{
  "format": "geo-location",
  "dd": "32.11486, 20.06859",
  "dms": "320653.5N 0200406.92E",
  "latitude": 32.11486,
  "longitude": 20.06859,
  "mgrs": "34SDA1213253547",
  "name": "Benghazi, Libya"
}
````

### Submitting User Service Requests

User Service requests can be submitted to Piazza via the [Pz Gateway](https://github.com/venicegeo/venice/wiki/Pz-Gateway).  All User Service requests are submitted using **POST /job**

For details on how to submit user service requests via the gateway, see [User Service Requests via the Gateway](https://github.com/venicegeo/venice/wiki/User-Service-Requests-via-the-Gateway)


User Service requests can be submitted to Piazza via the [Pz Gateway](https://github.com/venicegeo/venice/wiki/Pz-Gateway).  All User Service requests are submitted using **POST /job**

Below are examples of how to submit requests.

#### Registering a Service via the Gateway
To register a service, metadata about the user service needs to be sent.  User service metadata is represented as JSON and maps to the ResourceMetadata object once the user service request is submitted.  For details on the metadata associated with User Services, see [ResourceMetadata object](https://github.com/venicegeo/pz-jobcommon/blob/master/src/main/java/model/job/metadata/ResourceMetadata.java) for details.  Below is an example of the minimum data parameters that should be specified when registering a service.

````
{     
    "apiKey": "my-api-key-38n987",     
    "jobType": {         
                    "type": "register-service",        
                    "data" :    {          
                                    "name":"gdaldem",            
                                    "description":"Gdaldem Service - Localhost", 
                                    "url":"http://pzsvc-gdaldem.cf.piazzageo.io/gdaldem",     
                                    "method":"POST",  
                                    "params": [], 
                                    "requestMimeType":"application/json", 
                                    "responseMimeType":"application/json"
                                }     
                }  
} 

````

The response provided back from the gateway is the jobId.  This jobId is used to track the status of the job.  Below is an example of what is returned.
````
{
  "type": "job",
  "jobId": "cb5ae6a1-2d90-48c4-bee4-4e620dd5dc0f"
}
````

##### Getting a Status of a Job

To get a status of a job, submit a GET request to the pz-gateway.  For example, to get the status of a registered user service, perform the following GET request.
````
{     
    "apiKey": "my-api-key-38n987",     
    "jobType": {          
                   "type": "get",       
                   "jobId": "cb5ae6a1-2d90-48c4-bee4-4e620dd5dc0f"     
     }  
}  
````
The job manager returns the status of the submitted job.  In this case, the result of the registered user service is returned with the resourceId of the registered service.  the resourceID is used to manage the registered user service.

````
{
  "type": "job",  
  "jobId": "cb5ae6a1-2d90-48c4-bee4-4e620dd5dc0f",  
  "result": {  
    "type": "text",  
    "text": "{\"headers\":{},\"body\":[\"{\"resourceId\":\"123-345-456616245379562\"}\"],\"statusCode\":\"OK\"}"  
  },  
  "status": "Success"  
}   
````
#### Executing a Service
Once a user service is registered, it can be executed by sending in runtime values.  Below is an example on how to execute the service registered above.  The payload sent to the service controller is in the "data" section.  

resourceID : The Id of the user service
dataInputs : A list of parameters
dataInput  : Used if there is a single parameter.  In this example, the input is sent as a JSON payload via POST (see how the service was registered).
````
{     
    "apiKey": "my-api-key-38n987",     
    "jobType": {         
                    "type": "execute-service",         
                    "data" : {         
                                  "resourceId" : "123-345-456616245379562"  ,       
                                  "dataInputs" : { }  ,    
                                  "dataInput":"{\"source\" :{\"bucket\":\"venicegeo-sample-data\",\"key\": \"raster/elevation.tif\"},\"function\":\"hillshade\", \"destination\" : { \"bucket\":\"venicegeo-sample-data\", \"key\": \"temp/parrot.tif\"}}" 
                             }  
               } 
}

````

When the job is executed, then you will receive a job id to use to monitor the progress of the User Service.
````
{
  "type": "job",
  "jobId": "289b957f-6031-436c-be32-a1d39154c336"
}
````

To obtain status of the job (executing a service), perform another get using the provided job id.  
````
{     "apiKey": "my-api-key-38n987",     
      "jobType": 
      {         "type": "get",         
                "jobId": "289b957f-6031-436c-be32-a1d39154c336"     
      } 
}
##### Getting the Resource Data
`````
If the User service has finished executing, a _dataId_ is provided in the response.  The dataId is used to retrieve the data from the executed User service.

````
Response
{
  "type": "status",
  "jobId": "289b957f-6031-436c-be32-a1d39154c336",
  "result": {
    "type": "data",
    "dataId": "0ae3a522-08a2-4e4b-9bac-fa37803001d6"
  },
  "status": "Success"
}
````
With this _dataId_, a call to get the resource data can be made to retrieve the data.

````
{   
    "apiKey": "my-api-key-38n987", 
    "jobType":  
    {         
        "type": "get-resource",           
        "resourceId": "0ae3a522-08a2-4e4b-9bac-fa37803001d6"     
    }   
}  
````