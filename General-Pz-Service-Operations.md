For consistency across our APIs, Pz services are encouraged to support these common endpoints and query parameters.

_(This is not a requirement now, just a Good Idea. `pz-logger`, `pz-uuidgen`, and `pz-workflow` already follow these conventions.)_


***

## Pagination Query Parameters

The "pagination" query parameters are used in some `GET` endpoints.

* `size`: number of results to return (integer)
* `from`: initial result (integer)
* `key`: the field to use for sorting (string)
* `order`: indicates ascending or descending order (bool, false is ascending)

For example, these two calls will return the 60 most recent log messages, in batches of 30:

    GET /messages?size=30&from=0&key=stamp&order=true
    GET /messages?size=60&from=30&key=stamp&order=true

Pagination is currently supported only on the `GET` endpoints for `pz-logger` and `pz-workflow`.

***

## Health Check Endpoint

### `GET /`

Requests a "health check" for the service.

The returned status code is `200` and a body with a short, friendly text string.

***

## Admin Endpoints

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

(this endpoint is not to be used anymore)

