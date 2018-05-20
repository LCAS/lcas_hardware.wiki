**Setup**

1) Supply the 12V power to the Septentrio board and connects the USB port to the computer (or on-board NUC) which will create two ports (\dev\ttyACM0 and \dv\ttyACM1).
2) After plugging in the USB cable and connect to the web interface using **192.168.3.1**
3) Satellite Status, Communication ports, logging data informations can be seen in the web interface.
 
**RTK Connection**

1) For RTK connection using NTRIP account, first the Septentrio board needs internet.
2) Therefore a new ethernet connection with a custom ethernet address should be created under the communication section in the web interface.
3) Create the new wired Connection in the user computer with the same ethernet network address manually and on the "IPv4 Settings tab", select Method: "Shared to other computers" in order to send the wifi from the user computer to septentrio via ethernet cable.
4) In the Corrections input section, add the respective NTRIP account and choose a mount point of interest.