# Installation
This guide will cover how to set up 640gAndroidUploader to send CGM and pump status data to your Nightscout site. Please make sure that you have everything you need as outlined on the [prerequisites page](https://github.com/pazaan/640gAndroidUploader/wiki/Getting-Started:-Prerequisites).

# Preparing
* Turn on your Android device and ensure you are connected to Wi-Fi
* Navigate to `Settings > Security`
* Turn on the `Unknown Sources` setting (this allows you to install APK files outside of the Google Play Store)
* Open the install APK and accept the app's access rights.
* Open the app icon and select the `Preferences` menu, changing the `REST API Upload` option to `on` set the `API BASE URL` to 
`https://apisecret@your.nightscout.site/api/v1/`
* Click the Back Arrow
* Plug in your Bayer Contour Next Link 2.4 to your phone using your OTG cable
* Select the `Register USB Stick` menu option
* Follow the On-Screen instructions
* Once you have returned to the main screen, press the `Get Now` button
* You should see a status message in the log area below the buttons, and the top section should update with status information from your pump
* Your numbers should arrive on Nightscout within a minute or two.

Enjoy your data in the Nightscout cloud 😃 
