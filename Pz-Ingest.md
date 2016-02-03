# Ingest

Inspects and ingests data & metadata into the Piazza system. 

## Vagrant

Run ``vagrant up`` to start the Ingest service. For Kafka messaging, the [Kafka Devbox](https://github.com/venicegeo/kafka-devbox) is also required to be running. This box will listen to Kafka messages fired by the [Dispatcher](https://github.com/venicegeo/pz-dispatcher).

## Running Locally

To run the Gateway service locally (without Vagrant), perhaps through Eclipse or through CLI, navigate to the project directory and run ``mvn clean install -U spring-boot:run``. 

## Interface

The Ingest service listens to Kafka messages fired by the Gateway and Dispatcher components. It does not contain a direct REST interface for interactions. In order to Ingest data, a message will be posted to the Gateway to create an Ingest job. The JSON payload shell for an Ingest Job takes on the form:

```
{
	"apiKey": "my-api-key-38n987",
	"jobType": {
		"type": "ingest",
		"data" : {
			// Metadata fields here
		}
	}
}
```

The metadata fields under the *data* tag are defined in the [Resource Metadata](https://github.com/venicegeo/pz-jobcommon/blob/master/src/main/java/model/job/metadata/ResourceMetadata.java) POJO object. When ingesting data, users will be encouraged to fill out as much metadata as possible.

The above JSON payload is sent via POST to the Gateway Jobs endpoint under the *body* parameter. For more information on Gateway Jobs, see the documentation for the [Gateway](https://github.com/venicegeo/pz-gateway). A File can also be specified in the POST request under the *file* parameter; such as the case when uploading Shapefiles for Ingest.

## Ingest Process

The Gateway will receive the Ingest Job request and then forward the request along, via Kafka, to the Dispatcher, where the Job Creation message is then forwarded along to the Ingest component. If a File is specified in the initial request, the Gateway will store this file on disk immediately and then upload to AWS S3 storage. The file path information is then attached to the message that the Ingest receives. 

As the message is consumed by the Ingest component, the first thing is to parse out any available metadata from the user request. Additionally, any other available metadata is also automatically extracted based on File paths or resource URLs specified. This metadata information is stored in the Mongo Database in the Resources collection. This collection stores all information for each bit of data Ingested into Piazza.

If the uploaded data was vector data that can be represented in PostGIS, then the Ingest process will also store this data in the Piazza PostGIS database.

## Example Formats

### Shapefile Ingest

The POST body, sent to the Gateway, for file uploads must be multipart. It will contain the `body` field which will contain the following payload:

```
{
	"apiKey": "my-api-key-38n987",
	"jobType": {
		"type": "ingest",
		"host", true
		"data" : {
			"resourceType": {
				"type": "shapefile"
			},
			"metadata": {
				"name": "My Test Shapefile",
				"description": "This is a test.",
				"classType": "unclassified"
			}
		}
	}
}
```

It will also contain the `file` field will which contain the bytes for the file being uploaded.

### Text Ingest

Great for testing! This will upload some Text into Piazza and will be stored within the Resource database. The JSON Payload for this request takes on this form:

```
{
	"apiKey": "my-api-key-38n987",
	"jobType": {
		"type": "ingest",
		"host", true
		"data" : {
			"resourceType": {
				"type": "text",
				"mimeType": "application/text",
				"content": "This text itself is the raw data to be ingested. In reality, it could be some GML, or GeoJSON, or whatever."
			},
			"metadata": {
				"name": "Testing some Text Input",
				"description": "This is a test.",
				"classType": "unclassified"
			}
		}
	}
}
```