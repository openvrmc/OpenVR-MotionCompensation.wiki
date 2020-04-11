###  1. What is the difference between this and OpenVR Input Emulator?
* Simpler UI
* Only one motion compensation mode: reference tracker
* Low pass filter that filters out any vibration picked up from the reference tracker

### 2. What HMDs are supported?
Every device that uses SteamVR is supported. [Supported Devices](https://github.com/openvrmc/OpenVR-MotionCompensation/wiki/Supported-Devices)

### 3. Do I need to mount a tracker to my Simulator?
Yes, as this is the only supported motion compensation mode.

### 4. My view jumps around, even with a low filter value!
Bass shakers and other continuous vibrations cause the internal IMU to drift. The software cannot compensate this drift. You need to dampen the tracker