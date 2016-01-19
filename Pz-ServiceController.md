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

1. Oracle Java Development Kit 1.8 (http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
2. Maven
3. MongoDB
4. Oracle VM VirtualBox (for running the ServiceController on individual VMs)
5. Vagrant 
6. *[[UUID Generator|Pz-UuidGen]]
7. *[[Logger|Pz-Logger]]
8. *[[Alerter|Pz-Alerter]]
9. *[[Discover|Pz-Discover]]
10. *[[Kafka|Pz-Kafka]]

_*These services are part of the Piazza Core. When these services are not available, the ServiceController defaults to standalone behavior._
## Obtaining 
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


