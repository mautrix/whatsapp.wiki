## Requirements
1. [Android Sdk](https://developer.android.com/studio/) You can use the full Studio suite or only the [command-line tools](https://developer.android.com/studio/#command-tools)
2. A PC with a webcam for scanning the QR-code the bot will give you later. This probably isn't the easiest way, but it worked for me.
3. A second PC/Screen for displaying the QR-code
## Create a virtual Android device
### Tools
The easiest way to create a virtual Android device is by downloading and installing [Android Studio](https://developer.android.com/studio/). This will give you a nice GUI to create a virtual Android device, and configure it. 
You could also use the SDK command line tools to create a device.
### Configuration
1. Select an android hardware profile that allows you to connect to the 'Play Store'. If you don't have a problem with downloading apk from apk mirrors/archives you can try a profile without this.
2. Set Back Camera to webcam via 'Show Advanced Settings'

Launch your device
## WhatsApp
1. Install WhatsApp
2. Launch and login - Beware this will log you out on any other device
3. Add contacts - You won't be able to find 'WebApp Web' without contacts.

You are now ready to link your virtual android to the bridge as described on the [Authentication Page](https://github.com/tulir/mautrix-whatsapp/wiki/Authentication) 
1. In the 'Chats screen' goto 'Menu' > 'WhatsApp Web'. This will open your configured Back Camera.
2. On your second screen/device start a chat with your 'whatsapp bridge bot' and request a `login`. The time-out window is tight. You can increase this window in the '[user.go](https://github.com/tulir/mautrix-whatsapp/blob/master/user.go#L148)' file. This will require you to reinstall the package with `go install`
3. If the QR-code was scanned successfully you are good to go.
4. In case you don't need the camera anymore don't forget to disable it or set it to something else than your webcam.

## Running Headless
Now that your device is ready and functioning you can start running it headless.

When you're going to run the device headless on another PC be sure to install the Android-Sdk on that PC as well. You can just copy over `.android/avd/<NameOfTheAvd>.avd` folder and the `.android/avd/<NameOfTheAvd>.ini` file to the `.android/avd/` of your destination device. 
Be sure to check, and if necessary correct,the absolute paths in both the <NameOfTheAvd>.ini and <NameOfTheAvd>.avd/config.ini files. There is one in each.

The following command will start your device headless using the emulator command found in `~/Android/Sdk/emulator`:

`emulator -avd <NameOfTheAvd> -no-skin -no-audio -no-window -no-snapshot`

The `-no-snapshot` isn't necessary, I just like to cold boot my device.
I have had some issues with the device going into sleepmode or becoming unresponsive after some time. 
This seems to be solved by activating the Whatsapp application after boot using adb found in `~/Android/Sdk/platform-tools`:

`adb -s <YourDeviceSerial> shell am start -n 'com.whatsapp/.HomeActivity'`

If you don't know `<YourDeviceSerial>` run `adb devices`

