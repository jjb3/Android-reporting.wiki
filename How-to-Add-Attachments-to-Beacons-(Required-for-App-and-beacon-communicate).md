# Overview
Attachments of beacons are read using Estimote Proximity SDK in the Android application. To add attachment to beacons the following steps are required. 

Detailed information on how to add attachments can be found in the following website: https://developer.estimote.com/proximity/android-tutorial/#prerequisites. However, I this wiki page I will skip the android integration, I will cover just the configuring the beacons and adding attachments to the beacons.

# 1. Create an [Estimote Account](https://cloud.estimote.com/#/signup)
* Use the same email address you used when purchasing the beacons. If somebody else bought the beacons for you, ask the person who bought them to transfer the beacons to your account (email address)

* Once you've created your account, log in to your user account.

![](https://user-images.githubusercontent.com/4998139/41878319-3ab9ceb8-789a-11e8-8120-0884fa755cc6.png)

* Once logged in your estimote cloud account, beacons under your account will be shown under the beacons tab.

![](https://user-images.githubusercontent.com/4998139/41881629-08607ede-78aa-11e8-88e5-22f6e2f12f1b.png)


# 2. Select beacon you want to add attachment.
Select the beacon you want to add the attachment and click edit.

![](https://user-images.githubusercontent.com/4998139/41882319-e97dc8b0-78ad-11e8-92c6-e9587997d3a1.png)


# 3. Adding Attachments to Beacons

1. Go to [cloud.estimote.com](https://cloud.estimote.com/) and select the beacon you want to add an attachment and click **"Edit"**.
2. A mandatory attachment for each beacon is to have the following key value pairs
  * Key - **"Institution"** Value - "Name of the institution"
  * Key - **"Bus Stop"** Value - "Name of Bus Stop"

3. Additional attachments can be added, but they are not required for the app to work properly.
4. Once done, click save.

Note: It is possible to add attachments to several beacons at once. For example, adding the key "Institution" value pair for all the beacons that will be installed at that institution.

# Done! Beacons can be recognized in the Reporter App.

 




