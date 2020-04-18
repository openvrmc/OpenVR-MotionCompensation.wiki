# How to test?
Download the installer and run it.<br>
Please make sure that the OpenVR-InputEmulator is disabled or uninstalled!<br>
To disable it: Go to Steam VR Settings -> Enable advanced settings (bottom left). Then go to Startup / Shutdown -> Manage Add-ons -> disable 00vrinputemulator.<br>
If you experience strange behavior, please disable all other add-ons that may interfere with the Motion Compensation. If you have found an add-on that does not work with the Motion Compensation, please report it under "Issues".

# Know problems
* New connected or disconnected devices may not show up in the UI.
* The "Identify" button does nothing

# How to report a bug?
Use the "Issues" page on this repository. Please use the following template:<br><br>
Version: <br>
HMD manufacturer: <br>
HMD type: <br>
Tracker manufacturer: <br>
Tracker type: <br>
OS: <br>
Game: <br>
**Steps to reproduce bug:**<br>
<br>
**Expected behavior:**<br>
<br>
**Actual behavior:**<br>
<br>
<br>
Log files<br>

# How to use the debug mode?
_The logger is currently disabled by default because of thread-related issues._<br>
The debug logger writes 10.000 data points. That's about 27 seconds.<br>
To log data, simply click on "Start logging". If MC is not yet enabled, the button will change its text to "Standby...". Enable MC to start logging data. The button text changes to "Stop logging".<br><br>
If you need to setup something and want to log a specific moment, enable MC and enable the logger when you are ready. The button text changes to "Stop logging".<br>
To stop logging, klick on the same button again when it says "Stop logging", or just close SteamVR.<br>
Location of the log is mentioned below.


# Where are the logs?
* Steam\SteamApps\common\SteamVR\drivers\00vrmotioncompensation\bin\win64\driver_motioncompensation.log
* %AppData%\OVRMC\OpenVRMotionCompensation\VRMotionCompensation.log
* Steam\logs\vrserver.txt
* Steam\SteamApps\common\SteamVR\MotionData.txt

# How to apply a Hotfix?
* .dll goes to Steam\SteamApps\common\SteamVR\drivers\00vrmotioncompensation\bin\win64
* .exe goes to Installdir\OpenVR-InputEmulator (default C:\Program Files\OpenVR-MotionCompensation) OpenVR-MotionCompensationOverlay.exe