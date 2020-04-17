###  1. What is the difference between this and OpenVR Input Emulator?
* Simpler UI
* Only one motion compensation mode: reference tracker
* Low pass filter that filters out any vibration picked up from the reference tracker

### 2. What HMDs are supported?
Every device that uses SteamVR is supported. [Supported Devices](https://github.com/openvrmc/OpenVR-MotionCompensation/wiki/Supported-Devices)

### 3. Do I need to mount a tracker to my Simulator?
Yes, as this is the only supported motion compensation mode.

### 4. Where to mount the tracker?
Close to your head. The mount has to be extremely sturdy! Zip ties, tape or Velcro will not be enough.

### 5. How does the filter value work?
The filter is a low pass filter. This means it only adapts slowly to a new value. The number is the rate at which the filter follows a new value. A '1' means immediate adoption of the value. Where a '0' means no adoption.<br>
A low filter-value will filter vibrations better, but you will notice a swimming or lagging picture, as it takes time for the filter to adapt to the real value.<br>
You have to find the sweet spot for your setup. A good starting point is 0.2 for Lighthouse-Tracked devices.

### 6. My view jumps around, even with a low filter value!
Bass shakers and other continuous vibrations cause the internal IMU to drift. The software cannot compensate this drift. You need to dampen the tracker