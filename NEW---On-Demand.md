# On Demand Endpoint

- Used for CRUD Operations to On Demand Activities
- Accessed via /ODAC/shows/api/od

## Requests

### GET

Response = 204 No Content

### POST

Response Expected = 201 Show Added

Endpoint Use: To Add a new On Demand Show

Requires a JSON Formatted request like the following:

{  
    "name": "Test Show", //Fre Text Name  
    "service": 12,  //Selected from the ID of the service/channel desired. MUST be an OD channel  
    "watching": "N",  // Y N  
    "episode": 0,  //Number  
    "series": 0,   // Number  
    "tags": ["Easy"]  //Tags are text based, dependant on the tag name the user desires  
}

Error Responses: 401 (Bad Request)

- Service has not yet been created - User needs to add the service prior to adding a show to it
- Service is not an OD service, rather a live tv service. Therefore, show can't be added as an OD show