# FAQ

----

#### [Frequently used terms](https://github.com/pazaan/640gAndroidUploader/wiki/Frequently-used-terms)

----

#### When registering the CNL stick, I get a `username or password` error, even though I'm sure they're correct

Unfortunately, when an error occurs on the CareLink website, the server does not distinguish between a login error and an internal server error. Please make sure you can log into the [European CareLink website](https://carelink.minimed.eu) via a browser on your device before reporting a new issue.

----

#### After registering the CNL I don't get a username/password error, but there are no `Registered Devices` in the list either

This occurs when the CNL USB stick has not been detected by the Android device
+ Quit the app and unplug and re-plug the CNL. You should see a pop-up asking to give the app access to the USB (check the "remember" flag)
+ Launch the app and press "Get Now". You should get a message that you can't use the USB stick without registering it
+ After registering you should see a "Serial Number: xxxxxxx" under "Registered Devices" with a cross next to it

If this still doesn't work, there might be a problem with your USB cable (can you swap it?), or your device may not support USB OTG. Try the USB OTG troubleshooter on the [Prerequisites page](https://github.com/pazaan/640gAndroidUploader/wiki/Prerequisites)

Unfortunately there is sometimes misleading information about whether a particular Android device supports USB OTG, and there have been cases where different versions of Android on the same device gave different results.

----

#### When I click `Get now` the status shows `Connecting to Contour Next Link` , then `Connected...` but then it says `Timeout communicating with Contour Next Link`

It's essential that the CNL has been used to upload pump data to the CareLink website. This may catch you out if you have been swapping CNLs.

Check that you have followed *all* the steps in [640G and CNL preparation](https://github.com/pazaan/640gAndroidUploader/wiki/Prerequisites)

----

#### Data is being uploaded to the Nightcout website but there are sometimes big gaps

Some Android device settings will affect this:
+ Power saving options - exclude the app
+ WiFi - select 'keep wifi on during sleep'
+ Some brands have their own power saving features - check those settings too (e.g. Sony - Stamina mode)

----

#### My Nightscout website shows IOB but I can't see IOB values from the pump

To get IOB from the *pump* your Nightscout website needs to have been deployed from the 'dev' branch. 
On the 'master' branch IOB is only from manual entries.
<br>
+ For more information on IOB see <http://www.nightscout.info/wiki/labs/the-nightscout-iob-cob-website>
<br>
+ If you know what this all means and are ready to deploy the 'dev' branch go to <https://nightscout.github.io/pages/test-beta/>

----

#### Can I charge the CNL and the Android device at the same time?

Yes - using adaptors like this one [Micro USB OTG Adapter with power input](http://www.ebay.co.uk/itm/231943187703?_trksid=p2057872.m2749.l2649&ssPageName=STRK%3AMEBIDX%3AIT)

<a target="blank" href="https://raw.githubusercontent.com/wiki/pazaan/640gAndroidUploader/images/CNL-charging-demo.jpg"><img src="https://raw.githubusercontent.com/wiki/pazaan/640gAndroidUploader/images/CNL-charging-demo.jpg" width="200"></a>

+ The adaptor takes external voltage from a charger via a micro USB socket, connects to the Android device via a micro USB plug, and to the CNL via a USB socket
  + Note the charger output power needs to be enough for both your device and the CNL (the standard charger for the CNL is rated 500mA / 0.5A, so add that figure to the rating on your device's charger to give the rating you need)
  + If the power output of the charger is not sufficient the CNL may not charge at all, or may charge over an extended period in "low power charging" mode

+ The USB adaptors come in left-handed and right-handed versions, so before you order
  + Carefully check the orientation of the adaptor with respect to the CNL and your chosen device
  + Check the positioning of the USB socket on your device - you might need an extension cable if it is too close to allow the CNL to connect

Finally
+ Note - many USB 'Y'-cables don't work, but if you find (or make) one that does please let us know.

----

#### Where can I get a spare Contour Next Link 2.4 ?

Unfortunately these are in very short supply in some countries (e.g. UK as of May 2016).

Note! 
If you are thinking of buying from another country, units of BG measurement - mg/dL and mmol/L - vary in use between different countries
+ These *must* match between the pump and the CNL 2.4, otherwise the devices will not connect with each other and therefore will not work with the uploader
+ This *cannot* be changed on the CNL 2.4 by the user as the setting is "preset and locked" according to the manual, and does not appear in any menus - not even the PIN locked Customer Service sub-menu (we've checked)

----
