# Alerter

**NOT READY FOR USE YET**

## Description

The Alerter allows you to add Conditions, send Events, and receive Alerts.

## Command Line App

The service is started as a command line app:

    $ pz-alerter [-local]

In local mode, the logger runs on `localhost:12342`. It expects the logger to be running on `localhost:12340` and uuidgen to be running on `localhost:12341`. It also assumes pz-discover, zookeeper, kafka, and elasticsearch are all running too.


## HTTP API

### `GET /`
### `POST /v1/events`
### `GET /v1/events`
### `GET /v1/alerts`
### `POST /v1/conditions`
### `GET /v1/conditions`
### `GET /v1/conditions/:id`
### `DELETE /v1/conditions/:id`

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
