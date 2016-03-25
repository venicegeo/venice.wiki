The Piazza Core Pz-Security project is an internal component that provides a REST endpoint for managing User and Role data. 

## Running Locally:

Run the following commands to retrieve the project and start the tomcat server hosting the web service:

    git clone git@github.com:venicegeo/pz-security.git
    mvn clean install -U spring-boot:run

## Endpoints

The REST service has the following endpoints:

### Retrieving Data:

Returns the usernames of all users defined:

    GET /users

Returns the roles for the username provided in the URL parameter:

    GET /users/<username>/roles

Returns the usernames of all users defined, along with the roles for that user:

    GET /users/roles



    