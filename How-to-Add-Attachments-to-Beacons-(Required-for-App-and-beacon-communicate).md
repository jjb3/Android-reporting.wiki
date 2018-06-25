# Overview
Attachments of beacons are read using Estimote Proximity SDK in the Android application. To add attachment to beacons the following steps are required. 

Detailed information on how to add attachments can be found in the following website: https://developer.estimote.com/proximity/android-tutorial/#prerequisites. However, I this wiki page I will skip the android integration, I will cover just the configuring the beacons and adding attachments to the beacons.

# 1. Create an [Estimote Account](https://cloud.estimote.com/#/signup)
* Use the same email address you used when purchasing the beacons. If somebody else bought the beacons for you, ask the person who bought them to transfer the beacons to your account (email address)

* Once you've created your account, log in to your user account.
![](https://user-images.githubusercontent.com/4998139/41878319-3ab9ceb8-789a-11e8-8120-0884fa755cc6.png)

# 2. Configuring Beacons

If beacons are from September - 2017 or older the following steps are mandatory. However, I recommend to do this step for all beacons to be sure that they will work. 

1. Download "Estimote" app from the App store or Google Play StoreGo to “Configuration”.
2. Find your beacon on the radar.
3. Log in with your Estimote Account.
4. Find “Estimote Monitoring”, and flip the switch! 

# 3. Adding Attachments to Beacons

1. Go to [cloud.estimote.com](https://cloud.estimote.com/) and select the beacon you want to add an attachment and click **"Edit"**.
2. A mandatory attachment for each beacon is to have the following key value pairs
  * Key - **"Institution"** Value - "Name of the institution"
  * Key - **"Bus Stop"** Value - "Name of Bus Stop"

3. Additional attachments can be added, but they are not required for the app to work properly.
4. Once done, click save.

Note: It is possible to add attachments to several beacons at once. For example, adding the key "Institution" value pair for all the beacons that will be installed at that institution.

# Done! Beacons can be recognized in the Reporter App.

 




