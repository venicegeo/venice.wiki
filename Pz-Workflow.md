# Workflow Service

**NOT READY FOR USE YET -- MODEL AND API STILL EVOLVING**

## Description

The Workflow allows you to add Triggers (a condition and an action), send Events, and receive Alerts.

A _Trigger_ is posted to Piazza by a client. Its payload describes the "condition" (kind of event to be watched for, e.g. "whenever a TIFF is loaded" or "when filter Foo cries foul") and the task (what job to perform when condition met, e.g. "ring bell" or "halt and catch fire").

An _Event_ is posted to Piazza by a user or some service (internal or external). The payload describes the kind of event and data associated with that event, e.g. "Data Load Event: filename foo.tif, bbox x1,y1,x2,y2".

An _Alert_ is added as a resource of the workflow service whenever an Event is received that matches one of the Triggers. The payload is the Trigger ID and the Event ID. For now, a user must poll the `/alerts` endpoint for new Alerts; the `?trigger=id` and `?after=date` query params are provided to make this somewhat more palatable. (Eventually, the Alerts will be posted to a kafka endpoint.)

## Command Line App

The service is started as a command line app:

    $ pz-workflow [-local]

In local mode, the logger runs on `localhost:12342`. It expects the logger to be running on `localhost:12340` and uuidgen to be running on `localhost:12341`. It also assumes pz-discover, zookeeper, kafka, and elasticsearch are all running too.


## HTTP API

### `GET /`

Requests a "health check" for the service.

The returned status code is `200` and a body with a short, friendly text string.

***

### `POST /v1/events`

Sends an Event to the workflow service.

The POST body is a JSON object:

    {
        "type": string for an event type,
        "date": timestamp string,
        "data": { ... }
    }

The event types supported right now are `Foo` and `Bar`. The data payload should be left empty.

### `GET /v1/events`

Requests all the Events. Returns an array of `Event` objects of the form:

    {
        "event-id": uuid string,
        "type": string for an event type,
        "date": timestamp string,
        "data": { ... }
    }

### `GET /v1/events:id`

Requests a specific Event. Returns the `Event` object.

### `DELETE /v1/events:id`

Delete a specific Event.

***

### `POST /v1/alerts`

Sends an Alert to the workflow service.

The POST body is a JSON object:

    {
        "trigger_id": string,
        "event_id": string
    }

### `GET /v1/alerts`

Requests all the Alerts.

Two query parameters are NOT YET supported that will filter the returned list:
* `trigger=id`: return only those Alerts with arising from the given Trigger
* `after=date` return only those Alerts that have happened since the given date

The returned value is an array of `Alert` objects of the form:

    {
        "id": uuid string,
        "trigger-id": uuid string,
        "event-id": uuid string,
    }

### `GET /v1/alerts/:id`

Requests a specific Alert. Returns an `Alert` object.

### `DELETE /v1/alerts/:id`

Deletes the alert specified by the id value.

***

### `POST /v1/triggers`

Sends a Trigger to the workflow service.

The POST body is a JSON object:

    {
        "title": short string,
        "condition": {
            "type": event type string,
            "query": the query string
        },
        "job": {
            "task": the thing to do string
        }
    }

### `GET /v1/triggers`

Requests all the Triggers. Returns an array of `Trigger` objects of the form:

    {
        "id": uuid string,
        "title": short string,
        "condition": {
            "type": event type string,
            "query": string
        },
        "job": {
            "task": string
        }
    }


### `GET /v1/triggers/:id`

Requests a Trigger by id. Returns a `Trigger` object.

### `DELETE /v1/triggers/:id`

Whacks the trigger specified by the id value.

***

### Common operations

This service includes the common endpoints described in [[General Pz Service Operations]].

The `admin settings` supported are:

    {
        "debug": "true"
    }

The `admin stats` supported are:

    {
        "starttime": "....",
    }
