# Logger

## Description

The Logger provides a system-wide, common way to record log messages.

The log messages are only stored in-memory today, but soon they will be sent to `logstash`.

## Command Line App

The service is started as a command line app:

    $ logger [-port 8080] [-hostname piazza.com]

The default port is `12340` and the default hostname is `localhost`.

## HTTP API

### POST /log

Sends a message to be logged. The message is given in the POST body as a JSON object:

    {
        "service": "log-tester",
        "address": "128.1.2.3",
        "time": "2007-04-05T14:30Z",
        "severity": "Info",
        "message": "The quick brown fox" 
    }

All five fields are required.

`time` must be a valid time string as per [[ISO 8601|https://en.wikipedia.org/wiki/ISO_8601]].

`severity` must be one of the following strings:
* **"Debug"** - _Only used during development, for debugging/tracing purposes._
* **"Info"** _- No action needed, I'm just being chatty and keeping you in the loop._
* **"Warning"** _- Something occurred which probably shouldn't have. I’m going to handle it for you this time, but you really should have this looked at by someone soon._
* **"Error"** - _I can’t do this. I've handled the exception so I’m not going to crash or anything, but I want you to know that I may not be in a happy place right now._
* **"Fatal"** - _I’m sorry, Dave. I’m afraid I can’t do that. System crashing, or likely to crash very soon._

### GET /log

Returns all log messages, one per line, formatted like this:

    [log-tester, 128.1.2.3, 2007-04-05T14:30Z, Info, The quick brown fox]

### `GET /log/admin` **NOT YET IMPLEMENTED**

Requests the state of the service.

The returned value is a JSON object:

    {
        "starttime": "....",
        "logger": {
            "num_messages": 13
        }
    }
