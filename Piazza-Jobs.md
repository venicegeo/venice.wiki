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
* [Search Metadata Ingest and Search Query Jobs](https://github.com/venicegeo/venice/wiki/Pz-Search-Services#search-through-the-piazza-workflow)

#### Service Controller Jobs

* [Register Service Job](https://github.com/venicegeo/venice/wiki/User-Service-Requests-via-the-Gateway#registering-a-service)
* [Describe Service Job](https://github.com/venicegeo/venice/wiki/User-Service-Requests-via-the-Gateway#describe-user-service)
* [List Services Job](https://github.com/venicegeo/venice/wiki/User-Service-Requests-via-the-Gateway#listing-user-services)
* [Execute Service Job](https://github.com/venicegeo/venice/wiki/User-Service-Requests-via-the-Gateway#executing-a-service)
* [Delete Service Job] (https://github.com/venicegeo/venice/wiki/User-Service-Requests-via-the-Gateway#delete-user-service)
* [Update Service Job] (https://github.com/venicegeo/venice/wiki/User-Service-Requests-via-the-Gateway#update-user-service)
* [Search Service Job](https://github.com/venicegeo/venice/wiki/User-Service-Requests-via-the-Gateway#search-user-services)

#### Workflow
* _TODO_

## Proposed API Migration

Propose API Endpoints for migrating from the single `/job` Gateway endpoint into more specific endpoint names. These endpoints should follow [18F API Guidelines and Standards](https://github.com/18F/api-standards)

#### Job Management

* Get Job Status _GET_ `/job/{jobId}`
* Abort _DELETE_ `/job/{jobId}`
* Repeat _PUT_ `/job/{jobId}`

#### Data Management Jobs

* Ingest _POST_ `/data`
* Get Resource _GET_ `/data/{dataId}`
* Search Query _GET_ | _POST_ `/data/query`
* Search Metadata Ingest _POST_ `/data/metadata` *Where is the use case?*
* Access Request _POST_ `/deployment`
* Access Fetch _GET_ `/deployment/{deploymentId}`
* Access File _GET_ `/file/{dataId}`

#### Service Controller Jobs

* Register Service _POST_ `/service`
* Describe Service _GET_ `/service/{serviceId}`
* List Services _GET_ `/service`
* Search Service _GET_ `/service?keywords=beachfront` _with query string_
* Delete Service _DELETE_ `/service/{serviceId}`
* Update Service _PUT_ `/service/{serviceId}`
* Execute Service _POST_ `/job`

#### Workflow

* Health check: `GET /`

* Add an event: `POST /events/:eventType`
* Get all events: `GET /events`
* Get all events of a specific type: `GET /events/:eventType`
* Get a specific event: `GET /events/:eventType/:id`
* Delete a specific event: `DELETE /events/:eventType/:id`

* Add an event type: `POST /eventtypes`
* Get all event types: `GET /eventtypes`
* Get a specific event type: `GET /eventtypes/:id`
* Delete a specific event type: `DELETE /eventtypes/:id`

* Add a trigger: `POST /triggers`
* Get all triggers: `GET /triggers`
* Get a specific trigger: `GET /triggers/:id`
* Delete a specific trigger: `DELETE /triggers/:id`

* Add an alert: `POST /alerts`
* Get all alerts: `GET /alerts`
* Get a specific alert: `GET /alerts/:id`
* Delete a specific alert: `DELETE /alerts/:id`

* Set/update the service's settings: `POST /admin/settings`
* Get the service's settings: `GET /admin/settings`
* Get the service's stats (metrics): `GET /admin/stats`
