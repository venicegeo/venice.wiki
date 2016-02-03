# Alerter

**NOT READY FOR USE YET**

## Description

The Alerter allows you to add Conditions, send Events, and receive Alerts.

## Command Line App

The service is started as a command line app:

    $ pz-alerter [-server localghost:8080] [-discover columbus.piazza.com:1492] [-debug]

The default port is `12342` and the default hostname is `localhost`.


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
