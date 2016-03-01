 [Registering a Service](#registering-a-service)  
 [Getting the Status of the Register Service Job](#getting-register-service-status)

User Service requests can be submitted to Piazza via the [Pz Gateway](https://github.com/venicegeo/venice/wiki/Pz-Gateway).  All User Service requests are submitted using **POST /job**


#### Registering a Service
To register a service, metadata about the user service needs to be sent.  User service metadata is represented as JSON and maps to the ResourceMetadata object once the user service request is submitted.  For details on the metadata associated with User Services, see [ResourceMetadata object](https://github.com/venicegeo/pz-jobcommon/blob/master/src/main/java/model/job/metadata/ResourceMetadata.java) for details.  Below is an example of the minimum data parameters that should be specified when registering a service.

````
{     
    "apiKey": "my-api-key-38n987",     
    "jobType": {         
                    "type": "register-service",        
                    "data" :    {          
                                    "name":"gdaldem",            
                                    "description":"Gdaldem Service - Localhost", 
                                    "url":"http://pzsvc-gdaldem.cf.piazzageo.io/gdaldem",     
                                    "method":"POST",  
                                    "params": [], 
                                    "requestMimeType":"application/json", 
                                    "responseMimeType":"application/json"
                                }     
                }  
} 

````

The response provided back from the gateway is the jobId.  This jobId is used to track the status of the job.  Below is an example of what is returned.
````
{
  "type": "job",
  "jobId": "cb5ae6a1-2d90-48c4-bee4-4e620dd5dc0f"
}
````

##### Getting Register Service Status

To get a status of a job, submit a GET request to the pz-gateway.  For example, to get the status of a registered user service, perform the following GET request.
````
{     
    "apiKey": "my-api-key-38n987",     
    "jobType": {          
                   "type": "get",       
                   "jobId": "cb5ae6a1-2d90-48c4-bee4-4e620dd5dc0f"     
     }  
}  
````
The job manager returns the status of the submitted job.  In this case, the result of the registered user service is returned with the resourceId of the registered service.  the resourceID is used to manage the registered user service.

````
{
  "type": "job",  
  "jobId": "cb5ae6a1-2d90-48c4-bee4-4e620dd5dc0f",  
  "result": {  
    "type": "text",  
    "text": "{\"headers\":{},\"body\":[\"{\"resourceId\":\"123-345-456616245379562\"}\"],\"statusCode\":\"OK\"}"  
  },  
  "status": "Success"  
}   
````
#### Executing a Service
Once a user service is registered, it can be executed by sending in runtime values.  Below is an example on how to execute the service registered above.  The payload sent to the service controller is in the "data" section.  

resourceID : The Id of the user service
dataInputs : A list of parameters
dataInput  : Used if there is a single parameter.  In this example, the input is sent as a JSON payload via POST (see how the service was registered).
````
{     
    "apiKey": "my-api-key-38n987",     
    "jobType": {         
                    "type": "execute-service",         
                    "data" : {         
                                  "resourceId" : "123-345-456616245379562"  ,       
                                  "dataInputs" : { }  ,    
                                  "dataInput":"{\"source\" :{\"bucket\":\"venicegeo-sample-data\",\"key\": \"raster/elevation.tif\"},\"function\":\"hillshade\", \"destination\" : { \"bucket\":\"venicegeo-sample-data\", \"key\": \"temp/parrot.tif\"}}" 
                             }  
               } 
}

````

When the job is executed, then you will receive a job id to use to monitor the progress of the User Service.
````
{
  "type": "job",
  "jobId": "289b957f-6031-436c-be32-a1d39154c336"
}
````

To obtain status of the job (executing a service), perform another get using the provided job id.  
````
{     "apiKey": "my-api-key-38n987",     
      "jobType": 
      {         "type": "get",         
                "jobId": "289b957f-6031-436c-be32-a1d39154c336"     
      } 
}
##### Getting the Resource Data
`````
If the User service has finished executing, a _dataId_ is provided in the response.  The dataId is used to retrieve the data from the executed User service.

````
Response
{
  "type": "status",
  "jobId": "289b957f-6031-436c-be32-a1d39154c336",
  "result": {
    "type": "data",
    "dataId": "0ae3a522-08a2-4e4b-9bac-fa37803001d6"
  },
  "status": "Success"
}
````
With this _dataId_, a call to get the resource data can be made to retrieve the data.

````
{   
    "apiKey": "my-api-key-38n987", 
    "jobType":  
    {         
        "type": "get-resource",           
        "resourceId": "0ae3a522-08a2-4e4b-9bac-fa37803001d6"     
    }   
}  
````
