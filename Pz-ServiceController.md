# Overview
The Piazza Core ServiceController manages and executes web services external to the Piazza core architecture.  It provides a REST API allowing developers to perform web service management activities.  The ServiceController also listens to Kafka topics dispatched from the Piazza Core Dispatcher, responds and handles web service management and execution Kafka messages.  Using the ServiceController, developers can:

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
To build the ServiceController, run a > _mvn clean install_ from the _**mainServiceController**_ directory.  
This will build the ServiceController and produce an executable jar which is placed in the **mainServiceController/target** directory.  

The name of the jar will be **_piazzaServiceController-<version number>.BUILD-SNAPSHOT.jar_**.

### Vagrant
TBD
Vagrant up....

##Running the ServiceController
The ServiceController is a Spring Boot application and can be run directly from the command line.
It uses an _**application.properties**_ file which contains port, hostname, database name and other information used by the ServiceController.  When the Piazza Discover Service is not available, the Service Controller utilizes information in the application.properties file to connect to supporting services.

This _**application.properties**_ file is located in the mainServiceController/conf directory and has to be present in the location that the ServiceController is started from.

To run the ServiceController from the _**mainServiceController/conf**_ directory, run the following command:

_> java –jar <path to the location of the servicecontroller.jar>/ piazzaServiceController-<version number>.BUILD-SNAPSHOT.jar_

This will run the ServiceController, after initializing, the following message will be displayed:

`_o.v.p.servicecontroller.Application : Started Application in 8.994 seconds (JVM running for 9.658)_`

## Getting Started, Using the ServiceController
The ServiceController comes with some sample services to help with getting started with using the ServiceController API.

To become familiar with the ServiceController, use data transfer tools such as **cURL** or UI data transfer tools such as **Postman** ( https://www.getpostman.com/) to interact with the ServiceController REST API.

### Registering a Service

### Executing a Service
