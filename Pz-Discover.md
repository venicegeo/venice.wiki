# PZ DISCOVER
A REST API for registering and discovering dependent services and resources in the Piazza ecosystem.

Your application can talk to pz-discover at `http://pz-discover.cf.piazzageo.io`.

## Usage
Endpoint documentation, and instructions for running locally are available in the [pz-discover README](http://github.com/venicegeo/pz-discover).

## Recommendations
If your service is to be discovered and used by other services in Piazza, it is recommended that you register your service at app initialization.

**Recommended Steps**  
* `GET` request for your app-name
* If HTTP Status is `200`, update the entry via a `POST`. If HTTP Status is `404`, register via a `PUT`.

If your app has clean shutdown functionality, issue a `DELETE` request during that process.

## Application Data Reference
This section should contain a reference for the `data:` key of your application name in pz-discover so other developers can see what the json structure of your configuration looks like.

### Kafka
**Request**  
```
GET: /api/v1/resources/kafka
```  
**Response**
```
{"type": "infrastructure",
 "brokers": "hostname:port"}
```

### Zookeeper
**Request**  
```
GET: /api/v1/resources/zookeeper`  
```
**Response**  
```
{"type": "infrastructure",
 "host": "hostname",
 "port": "2181",
 "chroot": "/pz.services"}
```

### pz-logger
**Request**  
```
GET: /api/v1/resources/pz-logger`  
```
**Response**  
```
{"type": "infrastructure",
 "host": "hostname",
 "port": "xxxx"}
```

### pz-uuidgen
**Request**  
```
GET: /api/v1/resources/pz-uuidgen`  
```
**Response**  
```
{"type": "infrastructure",
 "host": "hostname",
 "port": "xxxx"}
```

### pz-alerter
**Request**  
```
GET: /api/v1/resources/pz-alerter`  
```
**Response**  
```
{"type": "infrastructure",
 "host": "hostname",
 "port": "xxxx"}
```
