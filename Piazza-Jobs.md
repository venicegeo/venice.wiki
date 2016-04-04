The purpose of this wiki page is to outline the complete list of available Jobs that the [[Piazza Gateway|Pz-Gateway]] supports. Piazza Jobs are sent to the Gateway via [POST requests](https://github.com/venicegeo/venice/wiki/Pz-Gateway#job-request). Jobs are forwarded by the Gateway to the internal Piazza components. For full documentation on each individual component, see the [[Piazza Core Services|PiazzaCoreServices]] wiki. 

The Jobs listed in the lists below should map 1-to-1 with the [Java Job POJO Objects](https://github.com/venicegeo/pz-jobcommon/tree/master/src/main/java/model/job/type).

#### Job Management

* [Abort Job](https://github.com/venicegeo/venice/wiki/Pz-Gateway#job-abort)
* [Get Job Status](https://github.com/venicegeo/venice/wiki/Pz-Gateway#job-status)
* [Repeat Job](https://github.com/venicegeo/venice/wiki/Pz-JobManager#repeating-jobs)

#### Data Management Jobs

* [Ingest Job](https://github.com/venicegeo/venice/wiki/Pz-ingest#example-ingest-requests) _Shapefile, GeoTIFF, Text, WFS, GeoJSON_
* [Get Resource Job](https://github.com/venicegeo/venice/wiki/Pz-access#querying-metadata)
* [Access Job](https://github.com/venicegeo/venice/wiki/Pz-Access#accessing-data) _file downloads and GeoServer deployments
* [Search Query Job](https://github.com/venicegeo/venice/wiki/Pz-Search-Services#search-through-the-piazza-workflow)
* Search Metadata Ingest Job _TODO_

#### Service Controller Jobs

* [Register Service Job](https://github.com/venicegeo/venice/wiki/Pz-ServiceController#registering-a-service)
* Describe Service Job _TODO_
* List Services Job _TODO_
* [Execute Service Job](https://github.com/venicegeo/venice/wiki/Pz-ServiceController#executing-a-service)
* Delete Service Job _TODO_
* Update Service Job _TODO_
* Search Service Job _TODO_

#### Workflow
* _TODO_