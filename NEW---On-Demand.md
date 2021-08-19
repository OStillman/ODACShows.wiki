# On Demand Endpoint

- Used for CRUD Operations to On Demand Activities
- Accessed via /ODAC/shows/api/od

## Requests

### GET

Response = 200

Parameters:
- To Search for a Specific Show, pass the show ID via the URL with a paramter e.g. /od?show=1
- To Request ALL OD Shows, remove show paramter from URL

Response will be sent in the following format - replace od_show with od_shows if requesting all shows from server:

{  
    "od_show": [  
        {  
            "episode": 0,  
            "id": 12,  
            "name": "Test Show 1",  
            "series": 0,  
            "service": "1",  
            "watching": "N"  
        }  
    ]  
}  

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


### Deletion

- Send a HTTP Delete referencing the show you wish to delete via the parameter show e.g. ?show=1

Response:
- 204 No Content - Deletion is Successful
- 400 Bad Request - Deletion was unsuccessful, view the Error Message