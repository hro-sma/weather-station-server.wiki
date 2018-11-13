# Web API documentatie
Deze pagina bevat een documentatie van alle endpoints met een korte omschrijving.

## Ophalen weerupdates
`GET: http://hro-sma.nl/api/weatherupdates/`

Haal **alle** weerupdates op van de afgelopen 24 uur

`GET:
http://hro-sma.nl/api/weatherupdates?FromDate=1536581309&ToDate=1537200839`

Voor alle updates tussen 10/09/2018 en 17/09/2018


`GET: http://hro-sma.nl/api/weatherupdates/{id}`

Voor het ophalen van één specifieke weerupdate

`GET:
http://hro-sma.nl/api/weatherupdates/device/{device_id}`

Voor alle updates van vandaag voor een specifieke device (UTC based)

`GET:
http://hro-sma.nl/api/weatherupdates/device/{device_id}?FromDate=1536581309`

Voor alle updates tussen 10/09/2018 en vandaag voor een specifieke device (parameters zijn nullable)

`GET:
http://hro-sma.nl/api/weatherupdates/device/{device_id}?FromDate=1536581309&ToDate=1537200839`

Voor alle updates van een specifieke device tussen 10/09/2018 en 17/09/2018 (timespan is maximaal 72 hrs)

## Aanmaken weerupdates
`POST: http://hro-sma.nl/api/weatherupdates/`

Voeg een weerupdate toe. Dit endpoint is één maal per 5 minuten aan te roepen. De header `X-Device-Id` maakt het mogelijk om met meerdere weerstations vanaf één IP adres weerdata te uploaden.

**Headers** :
```
X-Device-Id f36962f4-d379-4cce-9537-a897a2608570
```

**Fields** :

```json
{
    "deviceId": "f36962f4-d379-4cce-9537-a897a2608570",
    "temperatureC": 24,
    "humidity": 52,
    "windspeed": 25
}
```

**Response**
- HTTP 201: Succesvol aangemaakt
- HTTP 400: JSON data is incorrect
- HTTP 429: Er is vaker dan 1x binnen 5 minuten data naar de server verstuurd.

**Belangrijk:** De bovenstaande data is een voorbeeld. Gebruik dus niet het bovenstaande `deviceId` maar maak een eigen ID aan. Zie "Apparaat registreren".