The first time the board boot it will generate an AP with the name: **My TinyGS**. Once connected to that network you should be prompted with a web panel to configure the basic parameters of your station. If that were not the case, you can access the web panel using a web browser and going to the url **192.168.4.1** 

<img width="369" alt="image" src="https://github.com/lightaprs/tinyGS/assets/48382675/b7be437e-2cbf-4deb-ad85-fc0dc8d51acb">

First thing you should click on the "Configure parameters" option and check out the [Ground Station configuration](https://github.com/G4lile0/tinyGS/wiki/Ground-Station-configuration) guide on TinyGS github page. It explains every parameter you need to fill in.

So we are not going to cover all parameters here, only following ones important for LightTracker Plus:

<img width="497" alt="image" src="https://github.com/lightaprs/tinyGS/assets/48382675/32837730-0d43-4e50-95da-555bd37befd4">


**BOARD TYPE**: The hardware board you are using. Select "**433MHz LightTracker Plus V1 SX1268**"

**OLED Bright**: Controls the brightness of the oled you can configure it acording to your taste. It is recommended to set a value lower than 100 to extend the life of the OLED.

**Enable TX**: This parameter enables or disables the TX function. In some of the frequencies used by satellites only licensed radio operators can transmit. The station will never transmit without your intervention but if you don't have a license we recomend to disable this option to avoid triggering a tx by mistake.

**Automatic tunning**: (Experimental) If this option is activated, the system will try to get the prediction from the satellites and set the radio parameters automatically to maximize the options of receiving a satellite.