![iKonvert Test Tool Application](https://github.com/digitalyacht/iKonvert/blob/master/Images/iKonvert_Tool.gif)

To help developers support the iKonvert gateway in the most efficient and cost effective way possible, Digital Yacht have created a QT based Application that demonstrates and provides source code examples of how different commands can be used to control and read the gateway.

As well as providing all of the source code, we have compiled and included a Windows executable of the QT App. It does not need installing just run the iKonvert_Tool.exe file and you will see this window.

![Opening Screen](https://github.com/digitalyacht/iKonvert/blob/master/Images/QT%20App%20First%20Screen.png)

If the gateway is the only USB Serial Port device connected then it will automatically select it and set the baud rate to 230400. If it shows a different COM port, then click the Settings cog-wheel and this window will open.

![Settings Dialogue](https://github.com/digitalyacht/iKonvert/blob/master/Images/QT%20App%20Settings.png)

In the settings window you can select…

* The COM port, baud rate and other serial port settings
* &quot;Local echo&quot; mode so that commands you send are displayed in the terminal
* &quot;Normal&quot; initialisation mode or if un-ticked &quot;All&quot; mode will be selected
* Base64 encoding display (default is HEX for ease of reading)
* Whether the Network Status Messages are displayed (can create too much clutter)
* The CSV log file you want to replay and the PGN TX rate it replays at
* Which RX and TX PGNs are included in the gateway&#39;s TX/RX Lists
  - All ON - ticks all PGNs
  - All OFF - unticks all PGNs
  - Load - displays the current lists stored in the gateway
  - Save - updates the gateway&#39;s TX/RX Lists with the currently display PGNs
  - Reset – does a factory reset

Once you have configured the settings you want, click the OK button and the commands will be sent to the gateway and you will be able to see them in the main Terminal Window….
