## Authorization

* **auth_token** : The authorization token that was provided to the user. This will be included in the HTTP header and not part of the data packet. It will be used to authorize communication with the server.


## Data packet

The data packet will be in `json` format with some subset of the following fields (depending on what the user has selected).

### Version

* **version** : The number of the version of the API offered by the server

### Location Data

The actual data of the following fields will not be sent if the "Location Data checkbox in the app setting is unchecked", instead `Const.DISABLE_UPLOAD` will be sent to the server. For now `Const.DISABLE_UPLOAD` is defined as empty string.

* **lat** : The latitude of the device's GPS location.

* **lng** : The longitude of the device's GPS location.

* **speed** : The GPS speed of the device. If the device is not moving, the speed will be 0.0. Note that the GPS speed becomes inaccurate if the device is moving at very low speed. The number is in meters/second over ground.

* **heading** : Heading is a number in the range (0.0, 360.0] in degrees. It is the angle between the device and true North. This may return `NULL` if the heading cannot be determined, which can happen at low speeds.

* **accuracy** : An integer giving the number of meters within which there is a 50% chance of including the actual location. If this is not available, return `NULL`.

### Accelerometer Data

The actual data of the following fields will not be sent if the "Accelerometer Data checkbox in the app setting is unchecked", instead `Const.DISABLE_UPLOAD` will be sent to the server. For now `Const.DISABLE_UPLOAD` is defined as empty string. The motion sensor type used is `TYPE_LINEAR_ACCELERATION`, meaning gravity is excluded.

* **acceleration_x** : Acceleration minus Gx on the x-axis in SI units (m/s^2)

* **acceleration_y** : Acceleration minus Gx on the y-axis in SI units (m/s^2)

* **acceleration_z** : Acceleration minus Gx on the z-axis in SI units (m/s^2)

### Beacon Data

The actual data of the following fields will not be sent if the "Beacon Data checkbox in the app setting is unchecked", instead `Const.DISABLE_UPLOAD` will be sent to the server. For now `Const.DISABLE_UPLOAD` is defined as empty string.

beacon_ids : Array of id's of all detectable beacons that match the specification string. Return an empty array if no such beacons are detected.

### Environmental Data

The actual data of the following fields will not be sent if the "Environmental Data checkbox in the app setting is unchecked", instead `Const.DISABLE_UPLOAD` will be sent to the server. For now `Const.DISABLE_UPLOAD` is defined as empty string.

* **pressure** : A number represents ambient air pressure in hPa. If the device does not have the pressure sensor, "-1.0" is sent.

* **temperature** : A number represents ambient air temperature in °C. If the device does not have the temperature sensor, "-1.0" is sent.

* **illuminance** : A number represents illuminance in lx. If the device does not have the light sensor, "-1.0" is sent.

### MAC address

The actual data of the following fields will not be sent if the "MAC address checkbox in the app setting is unchecked", instead `Const.DISABLE_UPLOAD` will be sent to the server. For now `Const.DISABLE_UPLOAD` is defined as empty string.

* **mac_address** : The mac address of the device. "02:00:00:00:00:00" is sent if the mac address lookup failed.

### Device ID

The actual data of the following fields will not be sent if the "Device ID checkbox in the app setting is unchecked", instead Const.DISABLE_UPLOAD will be sent to the server. For now Const.DISABLE_UPLOAD is defined as empty string.

* **device_id**: A unique id used to identify the device. For android device, the device_id is ANDROID_ID

### IMEI

The actual data of the following fields will not be sent if the "IMEI checkbox in the app setting is unchecked", instead `Const.DISABLE_UPLOAD` will be sent to the server. For now `Const.DISABLE_UPLOAD` is defined as empty string.

* **imei** : The imei of the device. Empty string is sent if it is not applicable.

### Power Status

The actual data of the following fields will not be sent if the "Power Status checkbox in the app setting is unchecked", instead `Const.DISABLE_UPLOAD` will be sent to the server. For now `Const.DISABLE_UPLOAD` is defined as empty string.

* **power_level** : A number in range (0.0, 1.0]. 1.0 means the power level of the device is at 100% at the time.
external_power : The value might be 0, 1 or 2. 0 means the device is not charging at the time; 1 means the device is charging via USB; 2 means the device is charging using AC adapter.

### Networking Status

The actual data of the following fields will not be sent if the "Networking Status checkbox in the app setting is unchecked", instead `Const.DISABLE_UPLOAD` will be sent to the server. For now `Const.DISABLE_UPLOAD` is defined as empty string.

* **networking_state** : the value might be 0 , 1 or 2. 0 means the device is not connected to internet at the time (which will never be sent to the server); 1 means the device is connected to internet via wifi connection; 2 means the device is connected to internet using cellar data.

### timestamp : The time stamp is generated when the data is sent. The time stamp is in the form of "xx-xx-xxxx xx:xx:xx".

Example json file:
```
{
        "version":"1",
	"lat":"33.81473255773138",
	"lng":"-84.42378156225858",
	"speed":"0.2",
	"heading":"10.389",
        "accuracy":"5",
	"acceleration_x":"-0.014365210197865963",
	"acceleration_y":"-0.5074211359024048",
	"acceleration_z":"0.032022446393966675",
	"beacon_ids": [
                        "b9407f30-f5f8-466e-aff9-25556b57fe6d:584:62780",
                      ],
	"pressure":"-1.0",
	"temperature":"-1.0",
	"illuminance":"1413.469970703125",
	"mac_address":"0:4:4b:57:16:5d",
	"device_id":"1b719a53fbf2d7f3",
	"imei":"",
	"power_level":"1.0",
	"external_power":"2",
	"networking_state":"1",
	"timestamp":"06-01-2017 01:07:51"
}
```
