### Job Workflow

The purpose of this page is to document the Workflow of the Piazza Core Job process, and aims to show how Piazza Jobs are created and processed, in order to give a better understanding of how the many internal Piazza Core components communicate.

### Job Sequence

The Sequence for Jobs is as follows:
* User POSTs a Job to the [Gateway](https://github.com/venicegeo/venice/wiki/Pz-Gateway)
* The Gateway validates the Job, and passes it to the [Dispatcher](https://github.com/venicegeo/venice/wiki/Pz-Dispatcher)
* Simultaneously, the Gateway returns the [HTTP response](https://github.com/venicegeo/venice/wiki/Pz-Gateway#job-request) to the User containing the ID of the Job
* The Dispatcher dispatches the [Kafka message](https://github.com/venicegeo/venice/wiki/Pz-Dispatcher#kafka-messages) that a Job is being created
* The [Job Manager](https://github.com/venicegeo/venice/wiki/Pz-JobManager) consumes this message and writes the Job metadata to the [Jobs Table](https://github.com/venicegeo/venice/wiki/Pz-JobManager#piazza-database--jobs-collection). 
* Simultaneously, some internal Worker component (such as [Access](https://github.com/venicegeo/venice/wiki/Pz-Ingest)) that is [designated to handle that Job](https://github.com/venicegeo/venice/wiki/Pz-Dispatcher#worker-component-subscriptions), will consume the Job message. 
* The Worker will periodically update the [Job Manager](https://github.com/venicegeo/venice/wiki/Pz-JobManager) with Status Updates as to the progress of the Job
* Once done, The Worker will alert the Job Manager that the Job has completed.
* Along the way, the User can query for [Job Status](https://github.com/venicegeo/venice/wiki/Pz-Gateway#job-status) by creating another POST request to the Gateway. This response will give the user the progress, and when done, the final Result of the Job.

The above process is described in the UML Diagram below:

![Job Sequence Diagram](https://raw.githubusercontent.com/venicegeo/venice/master/docs/img/uml-job.png)