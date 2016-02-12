For consistency across our APIs, Pz services are encouraged to support these common endpoints.

_(This is not a requirement now, just a Good Idea. `pz-logger`, `pz-uuidgen`, and `pz-alerter` already follow these conventions.)_

### `GET /`

Requests a "health check" for the service.

The returned status code is `200` and a body with a short, friendly text string.


### `GET /admin/stats`

Requests the current metrics for the service.

The returned value is a JSON object:

    {
        "starttime": "....",
        "<SERVICE_NAME>": {
            _fields specific to your service_
        }
    }

Fields might include things like the time the service started, how many requests it has served, etc.


### `GET /admin/settings`

Requests the configurable settings of the service.

The returned value is a JSON object:

    {
        _fields specific to your service_
    }

Fields might include things like a `debug` switch or a logging level.


### `POST /admin/settings`

Sets the configurable settings of the service.

The POST body is a JSON object:

    {
        _fields specific to your service_

    }


### `POST /admin/shutdown`

Requests the service to terminate itself.

The POST body must be a JSON object with the reason for the shutdown:

    {
        "reason": "Because it's Friday."
    }
