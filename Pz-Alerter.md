# Alerter

**NOT READY FOR USE YET -- MODEL AND API STILL EVOLVING**

## Description

The Alerter allows you to add Conditions, send Events, and receive Alerts.

A _Condition_ is posted to Piazza by a client. Its payload describes the kind of event to be watched for, e.g. "whenever a TIFF is loaded" or "when filter Foo cries foul".

An _Event_ is posted to Piazza by a user or some service (internal or external). The payload describes the kind of event and data associated with that event, e.g. "Data Load Event: filename foo.tif, bbox x1,y1,x2,y2".

An _Alert_ is added as a resource of the alerter whenever an Event is received that matches one of the Conditions. The payload is the Condition ID and the Event ID. For now, a user must poll the `/alerts` endpoint for new Alerts; the `?condition=id` and `?after=date` query params are provided to make this somewhat more palatable. (Eventually, the Alerts will be posted to a kafka endpoint.)

## Command Line App

The service is started as a command line app:

    $ pz-alerter [-local]

In local mode, the logger runs on `localhost:12342`. It expects the logger to be running on `localhost:12340` and uuidgen to be running on `localhost:12341`. It also assumes pz-discover, zookeeper, kafka, and elasticsearch are all running too.


## HTTP API

### `GET /`

Requests a "health check" for the service.

The returned status code is `200` and a body with a short, friendly text string.

### `POST /v1/events`

Sends an Event to the alerter.

The POST body is a JSON object:

    {
        "type": string for an event type,
        "date": timestamp string,
        "data": { ... }
    }

The event types supported right now are "Foo" and "Bar". The data payload should be left empty.

### `GET /v1/events`

Requests all the Events.

The returned value is a JSON map, from event IDs to event data:

    {
        "event-id": {
            "event-id": uuid string,
            "type": string for an event type,
            "date": timestamp string,
            "data": { ... }
        },
        "event-id": {
            ...
        },
        ...
    }

### `GET /v1/alerts`

Requests all the Alerts.

Two query parameters are NOT YET supported that will filter the returned list:
* `condition=id`: return only those Alerts with arising from the given Condition
* `after=date` return only those Alerts that have happened since the given date

The returned value is a JSON map, from alert IDs to alert data:

    {
        "alert-id": {
            "alert-id": uuid string,
            "condition-id": uuid string,
            "event-id": uuid string,
        },
        "alert-id": {
            ...
        },
        ...
    }

### `POST /v1/conditions`

Sends a Condition to the alerter.

The POST body is a JSON object:

    {
        "title": short string,
        "description": long string,
        "type": event type string,
        "user id": just some string for now
    }

### `GET /v1/conditions`

Requests all the Conditions.

The returned value is a JSON map, from condition IDs to condition data:

    {
        "condition-id": {
            "condition-id": uuid string,
            "title": short string,
            "description": long string,
            "type": event type string,
            "user id": just some string for now
            "start_date": time stamp string
        },
        "condition-id": {
            ...
        },
        ...
    }


### `GET /v1/conditions/:id`

Requests a Condition by id.

The returned value is a JSON object:

    {
        "condition-id": uuid string,
        "title": short string,
        "description": long string,
        "type": event type string,
        "user id": just some string for now
        "start_date": time stamp string
    }

### `DELETE /v1/conditions/:id`

Whacks the condition specified by the id value.

### `GET /v1/admin/stats`

Requests the current metrics for the service.

The returned value is a JSON object:

    {
        "starttime": "....",
    }

### `GET /v1/admin/settings`

Requests the configurable settings of the service.

The returned value is a JSON object:

    {
        "debug": "true"
    }

### `POST /v1/admin/settings`

Sets the configurable settings of the service.

The POST body is a JSON object:

    {
        "debug": "true"
    }

Only `debug` is supported and it must be string `true` or `false`.

### `POST /v1/admin/shutdown`

Requests the service to terminate itself.

The POST body must be a JSON object with the reason for the shutdown:

    {
        "reason": "Because it's Friday."
    }