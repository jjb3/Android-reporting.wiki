# BusGenius Setup and API (Version 1)
### 5/14/2018

This is a document to detail the setup of the system and API offered by BusGenius (BG) for RideSystems (RS) collaboration.


## Set up

BG will maintain a table matching hardware identifiers (imei) to buses
- A *location* device sends geolocation information to BG 

## API specifications

### Common data 

All URL calls to our API are prepended with:

`https://www.busgenius.com/api/v1/`

and must include in the HTTP **header**

Name     | Type     | Description
---------|----------|------------
auth_token |  string  | your transit system authorization token

NOTE:  BusGenius will issue an auth_token off-line for each transit system .



### General responses
All responses are in JSON format.  In addition to the response details for each call given below, each response always includes:

Name | Description
------|---------------
status | HTTP status code
message | description of success or error

---


## Geolocation data

### Post geolocation data 
```
POST .../geolocations
```
##### Input
Name     | Type     | Description
---------|----------|-------------
imei | string | identification of geo_device 
lat |  float  | The latitude as a decimal number
lng |  float  | The longitude as a decimal number
speed |  float  | The speed in meters per second
heading |  float  | The heading as degrees clockwise from North
accuracy |  float  | The accuracy in meters 
timestamp |  string  | timestamp of GPS location





##### Example responses

```
Status: 201 Created
{
  "status": "created",
  "message": "Geolocation for bus created",
  "id": 954,
  "lat": 41.0389,
  "lng": -111.6808,
  "speed": 10,
  "heading": 0,
  "accuracy": 2,
  "bus_id": 33,
  "driver_id": 44,
  "route_id": 14,
  "timestamp_raw": "2018-04-25T22:55:42 00:00",
  "timestamp": "2018-04-25T18:55:42.000-04:00",
  "ok": true
}
```
The field, `ok=true` indicates the geolocation was plausible.
If the geolocation is not plausible, typically because it is malformed or the accuracy exceeds a threshold, then `ok=false` and a :bad_request status is returned. 

```
  "lat": 41.0389,
  "lng": -111.6808,
  "speed": 10,
  "heading": 0,
  "accuracy": 50,
  "bus_id": 33,
  "driver_id": 44,
  "route_id": 14,
  "timestamp_raw": "2018-04-25T22:55:42 00:00",
  "timestamp": "2018-04-25T18:55:42.000-04:00",
  "ok": false
}
```
---



