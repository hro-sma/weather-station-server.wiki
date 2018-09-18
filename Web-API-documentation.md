# Web API documentation
This page contains all endpoints and a short description

## weatherupdates endpoint
`GET: http://weather-station-sma.azurewebsites.net/api/weatherupdates/`

Gets **ALL** weatherupdates (depricated)


`GET: http://weather-station-sma.azurewebsites.net/api/weatherupdates/{id}`

Gets a specific weatherupdate


`POST: http://weather-station-sma.azurewebsites.net/api/weatherupdates/`

Posts a new update.

**Fields** :

`{
"deviceId": "f36962f4-d379-4cce-9537-a897a2608570",
"tempratureC": 24,
"humidity": 52
}`
