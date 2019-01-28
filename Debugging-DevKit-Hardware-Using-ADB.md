The Clover devices supplied in the DevKit are Android OS based hardware that can be communicated with via the standard Android Debug Bridge (ADB) system provided by Google. 

You can read device logs in realtime in conjunction with debugging Point of Sale applications, can easily install and debug custom activities, and use all the ADB tools for rapid application development and increased visibility. You can use a different computer to debug the device than the POS software host in some network configurations.

(Note: Production Clover devices have all ADB and debugging options disabled in hardware for security and compliance reasons. All production custom activities must be installed through the Clover App Market.)

Setting Up ADB
--------------
Each of the OSs have different methods to setup. Check Google's current instructions. Usually this involves installing the proper JDK and Android development environments, and any necessary drivers such as the one required by Windows.

Debugging Notes
---------------

Notes to debug the device in TCP/IP using Android Debug Bridge (adb), especially on a VM where connecting to host and client OS in sequence may be required:

1. Plug the device into a laptop, then, as appropriate: 
   a. On a Mac, select **Connect to Mac**
   b. On a PC, open Device Manager and make sure the "ADB" driver is selected for this device rather than the Clover Device driver as necessary.
   c. On Linux, the setup is usually sufficient but check the distro's requirements.
2. This will set the device up for debugging via USB.
3. Enter `adb tcpip 5555` on the command line, this enables debugging over the network on port 5555.

NOTE: If you see the message `error: more than one device and emulator`, you will need to specify the device by ID. To do this:

1.  Enter `adb devices` on the command line. This will retrieve a list of available devices similar to the one below.

        List of devices attached
        C010UC43040345  device
        C030UQ50550081  device

2.  Modify the command from step 2 to include the ID for the device you want to set up.

    **Example:** `adb -s C030UQ50550081 tcpip 5555`

    This should cause the device to disconnect.

3.  Select **Connect to Windows**.
4.  Reconnect to the device using this command:

    `>adb connect 192.168.1.3:5555`

5.  Enter `adb logcat`, or connect with the debugger via IP.

    Example: `>adb devices`

    Your results will look like this:

        List of devices attached
        C010UC43040345  device
        192.168.1.3:5555 device