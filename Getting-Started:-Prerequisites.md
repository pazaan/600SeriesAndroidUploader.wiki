# Nightscout website software
To view BG and other data you will need to set up a working [Nightscout](https://github.com/nightscout/cgm-remote-monitor) website. 
+ *Note - If you wish to see the pump IOB in your Nightscout website, you will need to deploy the `dev` branch*

If you are not familiar with Nightscout [start here](http://www.nightscout.info/).


# Required Hardware

## Android device
This must have the following minimum features
+ Android 4.0.3 or above 
+ USB OTG (On-The-Go) capability   
 + *Note - this is essential and is sometimes difficult information to track down*

#### Known working Android devices and firmware
+ Samsung Galaxy S4 GT-I9505 (Lollipop 5.0.1)
+ Samsung J1 Ace (KitKat - v4.4)
+ Sony Z3 Compact (Lollipop - v5.1)
+ Motorola Moto G (2nd Generation) (Marshamallow - v6.0)
 + *Please [tell us about](https://github.com/pazaan/640gAndroidUploader/wiki/Support) other phones/devices you have used successfully* 

## USB OTG cable
This needs to be Micro-USB Male to USB A Female, and is used to connect the CNL meter to the Android device.
+ *e.g. https://www.amazon.co.uk/StarTech-com-5in-Micro-Host-Adapter/dp/B00B4GGW5Q)*

## Contour Next Link 2.4 BG meter  
It is strongly recommended to use a *spare* CNL meter for uploading data from your 640G - do not use your main BG meter
+ Note - the CNL meter must have been registered with the [European CareLink website](https://carelink.minimed.eu), i.e. it must have been used for at least one successful upload of BG meter or pump data

## Medtronic 640G insulin pump 
Although the 640gAndroidUploader only reads status information via the CNL, to help ensure safety it is strongly recommended that you disable the remote bolus feature:
 1. Make sure that your pump and compatible CNL meter are connected
 1. Go to the Remote Bolus screen on the 640G: Menu > Utilities > Remote Bolus  
 1. Select Remote Bolus to turn the feature off  
 1. Select Save  
