I have set up a location device in the db for our Simulation Transit System. The device has `imei=1001` and I associated it with a Bus named `test` with `bus_id=68`.   The `auth_token=NYj1iSTYowyoy18Vv1cFpdJC` for our Simulation System.

An example curl command to post a geolocation for this device is:

```
curl --header "auth_token: NYj1iSTYowyoy18Vv1cFpdJC" -d "imei=1001&lat=41.0389&lng=-111.6808&speed=10&heading=87&accuracy=2&timestamp=2018-05-20T01:47:26Z" -X POST https://www.busgenius.com/api/v1/geolocations
```
The JSON response is:
```
{
  "status": "created",
  "message": "Geolocation for bus created",
  "id": 3173746,
  "lat": 41.0389,
  "lng": -111.6808,
  "speed": 10,
  "heading": 87,
  "accuracy": 2,
  "bus_id": 68,
  "driver_id": null,
  "route_id": null,
  "timestamp_raw": "2018-05-20T01:47:26Z",
  "timestamp": "2018-05-20T01:47:26.000Z",
  "ok": true
}
```

This Android API will load additional values into the data payload, the above is an example of a rather minimal call.  The additional values added to the payload will not appear in the JSON response.

