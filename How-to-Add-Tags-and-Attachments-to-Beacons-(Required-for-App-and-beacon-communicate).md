# Overview
Attachments and tags of beacons are read using Estimote Proximity SDK in the Android application. To add attachment and tags to beacons the following steps are required. 

Detailed information on how to add attachments can be found in the following website: https://developer.estimote.com/proximity/android-tutorial/#prerequisites. However, I this wiki page I will skip the android integration, I will cover just the configuring the beacons and adding attachments to the beacons.

# How to add tag to beacon
The tag name has to match exactly the ones that are hardcoded on the application. Tags in this context stands for the type of beacons you want to track. Specifically the tag is to know in which institution the beacon belongs to. For example, The app tracks beacons from three different institutions.

![](https://user-images.githubusercontent.com/4998139/42353767-3a26b9d4-8088-11e8-9448-fe60c93c93d9.png)


## 1. Create an [Estimote Account](https://cloud.estimote.com/#/signup)
* Use the same email address you used when purchasing the beacons. If somebody else bought the beacons for you, ask the person who bought them to transfer the beacons to your account (email address)

* Once you've created your account, log in to your user account.

![](https://user-images.githubusercontent.com/4998139/41878319-3ab9ceb8-789a-11e8-8120-0884fa755cc6.png)

* Once logged in your estimote cloud account, beacons under your account will be shown under the beacons tab.

![](https://user-images.githubusercontent.com/4998139/41881629-08607ede-78aa-11e8-88e5-22f6e2f12f1b.png)

## 2. Select beacon you want to add a tag.
Select the beacon you want to add a tag. A tag in this context will be the institution in which the beacon will be located. 

![](https://user-images.githubusercontent.com/4998139/42353985-67e6d31c-8089-11e8-9efb-06280cad5c64.png)

**Note: The name of the tag has to match exactly the ones found on the application or when the application in the future will download from the server**

![](https://user-images.githubusercontent.com/4998139/42353285-33e65ece-8085-11e8-9810-28b69a6fca46.png)

Click save and done. You've added a tag to the beacon.

***
# How to add attachments to the beacons.
Once logged in like step 1. and 2. on how to add a tag to the beacons, follow the next steps.

## 1. Select beacon you want to add attachment.
Select the beacon you want to add the attachment and click edit.

![](https://user-images.githubusercontent.com/4998139/41882381-3838cd06-78ae-11e8-88c4-68434e08e322.png)

## 2. Click on "**Beacon Attachment**" tab. 
From here, you will be able to add attachments. **Mandatory attachment** for each beacon is to have the following key value pairs
  * Key - **"Institution"** Value - "Name of the institution"
  * Key - **"Bus Stop"** Value - "Name of Bus Stop"

Additional attachments can be added, but they are not required for the app to work properly. Once done, click save.

![](https://user-images.githubusercontent.com/4998139/41882637-a84e6bf4-78af-11e8-82f0-5b0fa7872926.png)

## Done! Click save and beacons can be recognized in the Reporter App.

**Note**: It is possible to add attachments to several beacons at once. For example, adding the key "Institution" value pair for all the beacons that will be installed at that institution by selecting all beacons and click settings.

## 1. Select all beacons and click "Edit"

![](https://user-images.githubusercontent.com/4998139/41882769-50b16fb2-78b0-11e8-95cb-8233d6656477.png)

## 2. A warning will show up while adding the attachment that the best will be done to match requested settings/

![](https://user-images.githubusercontent.com/4998139/41882917-3f2d3676-78b1-11e8-9ec9-c04d5c0c6acf.png)




