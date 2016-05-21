# Nightscout website software
To view BG, SG and other data from your pump you will need to set up a working [Nightscout](https://github.com/nightscout/cgm-remote-monitor) website. 
+ *Note - If you wish to see the pump IOB in your Nightscout website, you will need to deploy the `dev` branch*

If you are not familiar with Nightscout [start here](http://www.nightscout.info/).


# Required Hardware

## Android device
This must have the following minimum features
+ USB OTG (On-The-Go) capability   
 + *Note - this is essential and is sometimes difficult information to track down*
+ Android 4.0.3 or above 

###### See this list of user tested [Compatible Android devices and firmware](Compatible Android devices and firmware)

## USB OTG cable
This needs to be Micro-USB Male to USB A Female, and is used to connect the CNL meter to the Android device.
+ *e.g. https://www.amazon.co.uk/StarTech-com-5in-Micro-Host-Adapter/dp/B00B4GGW5Q)*

## Contour Next Link 2.4 BG meter  
It is strongly recommended to use a *spare* CNL meter for uploading data from your 640G pump - do not use your main BG meter

## Medtronic 640G insulin pump 
Your usual pump

# Getting ready

## 640G and CNL preparation
1. Ensure that the batteries are in a good state of charge on all the devices
1. On your pump check that the time is set correctly
  + *Glucose readings with timestamps from the future will cause problems for your Nightscout website!*
1. The pump must have been registered with the [European CareLink website](https://carelink.minimed.eu)
1. The CNL meter and the pump must have been paired / 'connected' with each other
1. The CNL meter must also have been registered with the European CareLink website, i.e. it must have been used for at least one successful upload of pump data
1. Although the 640gAndroidUploader only reads status information via the CNL, to help ensure safety it is strongly recommended that you disable the remote bolus feature:
 1. Go to the Remote Bolus screen on the 640G: Menu > Utilities > Remote Bolus  
 1. Select Remote Bolus to turn the feature off  
 1. Select Save  