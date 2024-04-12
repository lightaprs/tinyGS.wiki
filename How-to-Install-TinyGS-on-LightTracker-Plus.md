If you have a LightTracker Plus and want to install or update TinyGS firmware, you can use one of the following methods:

## Download Latest TinyGS Firmware Customized for LightTracker Plus

Download latest firmware (lightracker_plus_tinygs_firmware_vX_X_X.zip) to your computer using the following link: [https://github.com/lightaprs/tinyGS/releases](https://github.com/lightaprs/tinyGS/releases) and extract *.bin files to any folder.

## Method 1: Web OTA Firmware Install/Update

If [LightLoRaAPRS](https://github.com/lightaprs/LightLoRaAPRS) is already installed in your device, you can use "**Web (OTA) Firmware Update**" option in Setup Menu to install TinyGS firmware. If not, skip to **Method 2**

### 1. Put Your Device in Setup Mode

To access the setup menu, first, put your device in setup mode. You can do this by resetting your device using the "**RESET**" button or by powering it off and on again. Upon startup (within 7 seconds), press the "**BOOT**" button three times. This action will put your device in setup mode, and you will see Access Point information on the OLED display if connected.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/eed5ee7e-6130-45c4-8827-445f2ecc2130)

### 2. Connect to Your Device's Wi-Fi Access Point:

Connect your computer to the following Access Point listed in your computer's Wi-Fi settings:

**SSID:** Light_Tracker_Plus

**Password:** Light12345

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/0a237cf8-3b3e-4241-a12d-861b39070cb3)

After connecting, type the following URL into your browser's address bar (preferably Chrome if possible) and press enter:

**URL:** http://192.168.4.1

### 3. Setup Menu

Click on the "**Web (OTA) Firmware Update**" option.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/ffaad96c-df4c-43c5-9c49-fbf0c7c06861)

### 4. Choose Firmware

Select the "**firmware.bin**" file downloaded in the first step.

<img width="474" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/2db7dcd8-a3c6-4f3d-a8ad-51efc4f14534">

Then click on the "**Update**" button to start the update process.

<img width="460" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/c5d67dd4-6c10-4375-86a3-bf32c6a6498d">

Your device will restart automatically if the update process completes successfully. You can check out -> * [TinyGS Configuration](https://github.com/lightaprs/tinyGS/wiki/TinyGS-Configuration)

## Method 2: ESPTOOL - Firmware Upload via Web Interface

The easiest way to upload firmware to ESP32-based devices is through Chrome using the following address. This way, you won't need to install any programs on your computer.

[https://espressif.github.io/esptool-js/](https://espressif.github.io/esptool-js/)

When you open the above link with Chrome on your computer, you will see a page like the one below.

<img width="542" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/498c6030-bf2b-4a41-b0b9-d4eed99d7b33">

On the opened page, first, click the "Connect" button, and you will see a popup window like the one below.

<img width="469" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/d023d95f-9810-4188-9f5f-5e800dee2062">

In the popup window above, select the line that says "**USB JTAG/serial debug unit**" and then click the "**Connect**" button.

**IMPORTANT NOTE:** If you do not see a line that says "**USB JTAG/serial debug unit**," either you may not have put your device into programming mode as described in the first step, or the Device Manager in the Windows operating system has not granted access permission to the USB connection.

<img width="686" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/bb5f0caa-0d53-40c6-96d3-170218ef744b">

After clicking "**Connect**," if you see the messages highlighted within the red frame in the black console screen on the main page, it means your device is ready to receive firmware (software) upload.

<img width="607" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/a2fd7e1a-6d7b-481e-b281-225cca5aa8c9">

Before selecting the firmware file, you should first change the Flash Address value to **0x10000**. (**IMPORTANT**: When the page is loaded, it comes with the default value of 0x1000, but you need to change it to 0x10000. In other words, you need to add one more zero at the end.)

**Flash Address:** 0x10000

**File         :** firmware.bin

After that, use the "**Choose File**" option to select the firmware.bin file that you downloaded.

After updating the Flash Address to **0x10000** and selecting the firmware file, click the "**Program**" button as shown in the screenshot below.

<img width="662" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/043d36e0-0382-4243-86a7-daadbab35317">

Then, the firmware uploading process to the device begins. After about 7-8 seconds, you should see a log at the bottom of the console screen like the one below.

<img width="628" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/01f97ff6-7cce-413c-8086-42165e1d3004">