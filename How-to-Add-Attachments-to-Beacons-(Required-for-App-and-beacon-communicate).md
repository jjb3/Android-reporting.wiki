# Overview
Attachments of beacons are read using Estimote Proximity SDK in the Android application. To add attachment to beacons the following steps are required. 

Detailed information on how to add attachments can be found in the following website: https://developer.estimote.com/proximity/android-tutorial/#prerequisites. However, I this wiki page I will skip the android integration, I will cover just the configuring the beacons and adding attachments to the beacons.

# 1. Create an [Estimote Account](https://cloud.estimote.com/#/signup)
* Use the same email address you used when purchasing the beacons. If somebody else bought the beacons for you, ask the person who bought them to transfer the beacons to your account (email address)

* Once you've created your account, log in to your user account.
![](https://user-images.githubusercontent.com/4998139/41878319-3ab9ceb8-789a-11e8-8120-0884fa755cc6.png)

# 2. Configuring Beacons

If beacons are from September - 2017 or older the following steps are mandatory. However, I recommend to do this step for all beacons to be sure that they will work. 

1. Download "Estimote" app from the App store or Google Play Store and open the app.

![](https://user-images.githubusercontent.com/4998139/41879975-99fa71f0-78a1-11e8-839a-2a57ce1d4491.png)

2. Click "Configurations"

![](https://user-images.githubusercontent.com/4998139/41880003-b10da470-78a1-11e8-833b-c6462af70944.png)

3. Log in with your Estimote Account.
![](https://user-images.githubusercontent.com/4998139/41879597-ead18a16-789f-11e8-9e04-b6c8424f3dc0.png)

4. Find your beacon on the radar.

![](https://user-images.githubusercontent.com/4998139/41879679-475a853a-78a0-11e8-8d02-27ad9892138f.png)

**NOTE**: if Access mode is in "Development" you can edit beacon settings without being logged in. However, you need to change this into "Deployed and Protected" for it to be modifiable only by the owner and prevent unauthorized users to change beacon settings.

![](https://user-images.githubusercontent.com/4998139/41880086-f36d4b22-78a1-11e8-9ed8-3aebb8cd8273.png)

5. Click "Broadcasting and click on "Estimote Monitoring". If off, flip the switch and estimote monitoring is enabled! Now beacon will broadcast any previously configured attachments.
![](https://user-images.githubusercontent.com/4998139/41879886-204c1886-78a1-11e8-8ff1-b28c5e05b821.png)

# 3. Adding Attachments to Beacons

1. Go to [cloud.estimote.com](https://cloud.estimote.com/) and select the beacon you want to add an attachment and click **"Edit"**.
2. A mandatory attachment for each beacon is to have the following key value pairs
  * Key - **"Institution"** Value - "Name of the institution"
  * Key - **"Bus Stop"** Value - "Name of Bus Stop"

3. Additional attachments can be added, but they are not required for the app to work properly.
4. Once done, click save.

Note: It is possible to add attachments to several beacons at once. For example, adding the key "Institution" value pair for all the beacons that will be installed at that institution.

# Done! Beacons can be recognized in the Reporter App.

 




