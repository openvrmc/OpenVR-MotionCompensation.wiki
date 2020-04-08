# How to test?
Download the installer and run it.<br>
Please make sure that the OpenVR-InputEmulator is disabled or uninstalled!<br>
To disable it: Go to Steam VR Settings -> Enable advanced settings (bottom left). Then go to Startup / Shutdown -> Manage Add-ons -> disable 00vrinputemulator.<br>
If you experience strange behavior, please disable all other add-ons that may interfere with the Motion Compensation. If you have found an add-on that does not work with the Motion Compensation, please report it under "Issues".

# Know problems
* New connected or disconnected devices may not show up in the UI.
* * Work-Around: Reopen UI
* Filter value is not saved
* WMR and Pimax devices: blank screen after a few seconds

# How to report a bug?
Use the "Issues" page on this repository.
Please include your system info's, such as HMD manufacturer, type, your OS and also please upload the log files.

# Where are the logs?
* Steam\SteamApps\common\SteamVR\drivers\00vrmotioncompensation\bin\win64\driver_motioncompensation.log
* %AppData%\OVRMC\OpenVRMotionCompensation\VRMotionCompensation.log
* Steam\logs\vrserver.txt
* Steam\SteamApps\common\SteamVR\MotionData.txt (not in every version available)

# How to apply a Hotfix?
* .dll goes to Steam\SteamApps\common\SteamVR\drivers\00vrmotioncompensation\bin\win64
* .exe goes to Installdir\OpenVR-InputEmulator (default C:\Program Files\OpenVR-MotionCompensation) OpenVR-MotionCompensationOverlay.exe