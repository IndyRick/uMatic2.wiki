PLEASE READ AND UNDERSTAND ALL OF THESE DIRECTIONS BEFORE YOU UNDERTAKE A DIRECT FIRMWARE UPDATE OF THE MEGA 2560

If you don't want to mess around with the Arduino IDE, installing/modifying libraries, etc., then goto
[https://blog.zakkemble.net/avrdudess-a-gui-for-avrdude/](https://blog.zakkemble.net/avrdudess-a-gui-for-avrdude/) and follow the download & installation instructions for your operating system.

Copy [uMatic2_MEGA_2560_PRO.ino.mega.hex](https://github.com/IndyRick/uMatic2/blob/master/uMatic2_MEGA_2560_PRO.ino.mega.hex) to the AVRDUDESS install folder
- On the uMatic2_MEGA_2560_PRO.ino.mega.hex page, right-click the Raw button, and click Save link as...
- PLEASE NOTE: Failure to Save from the Raw button will give you a file that will corrupt your mega 2560.  You CAN recover from this error, but it's best to avoid it in the first place.

Connect your Arduino MEGA board to your computer using the micro USB port on the 2560 board itself - not the connector soldered directly to the printed circuit board..

Start AVRDudess and set it just like below (see NOTE following):

![AVRDUDESS screenshot](https://github.com/IndyRick/uMatic2/blob/master/AVRDUDESS.png)

NOTE: Please set the Port (from the drop-down list) and the Flash location (from the file picker) to match your computer

Click the Detect button
- If you see something like "Detected 1e9801 = ATmega2560", then your keyer is ready to program
- If you see something like "WARNING: Unable to detect MCU", that means you have a settings or communication problem
  - Double-check all settings and unplug/plug the cable until the board is detected.
  - NOTE: Programming won't be successful if the board is not detected.

Click the Program! button

Follow the instructions on the Nextion display to set your Call Sign

This is what a successful programming run looks like:
![Success screenshot](https://github.com/IndyRick/uMatic2/blob/master/AVRDudess_Success.png)