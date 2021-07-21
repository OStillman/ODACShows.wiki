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

`{`
    `"name": "Test Show",`
    `"service": 12,`
    `"watching": "N",`
    `"episode": 0,`
    `"series": 0,`
    `"tags": ["Easy"]`
`}`