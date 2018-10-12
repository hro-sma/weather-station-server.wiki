# Web API documentation
This page contains all endpoints and a short description

## weatherupdates endpoint
`GET: http://weather-station-sma.azurewebsites.net/api/weatherupdates/`

Gets **ALL** weatherupdates within the last 24hrs. (default values)

`GET:
https://weather-station-sma.azurewebsites.net/api/weatherupdates?FromDate=1536581309&ToDate=1537200839`

Voor alle updates tussen 10/09/2018 en 17/09/2018


`GET: http://weather-station-sma.azurewebsites.net/api/weatherupdates/{id}`

Gets a specific weatherupdate


`POST: http://weather-station-sma.azurewebsites.net/api/weatherupdates/`

Posts a new update.

**Fields** :

```json
{
    "deviceId": "f36962f4-d379-4cce-9537-a897a2608570",
    "tempratureC": 24,
    "humidity": 52
}
```

## weatherupdates/device endpoint
`GET:
https://weather-station-sma.azurewebsites.net/api/weatherupdates/device/f36962f4-d379-4cce-9537-a897a2608578`

Voor alle updates van vandaag voor een specifieke device (UTC based)

`GET:
https://weather-station-sma.azurewebsites.net/api/weatherupdates/device/f36962f4-d379-4cce-9537-a897a2608578?FromDate=1536581309`

Voor alle updates tussen 10/09/2018 en vandaag voor een specifieke device (parameters zijn nullable)

`GET:
https://weather-station-sma.azurewebsites.net/api/weatherupdates/device/f36962f4-d379-4cce-9537-a897a2608578?FromDate=1536581309&ToDate=1537200839`

Voor alle updates van een specifieke device tussen 10/09/2018 en 17/09/2018 (timespan is maximaal 72 hrs)