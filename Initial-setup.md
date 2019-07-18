Work in progress - based on the original
- install Visual studio community
- clone https://github.com/microsoft/vcpkg to `~\projects\vcpkg`
- cd `~\projects\vcpkg`
- `.\bootstrap-vcpkg.bat`
- add `~\projects\vcpkg` to `PATH`
- clone the repo to `~\projects\OpenVR-MotionCompensation`
- `cd ~\projects\OpenVR-MotionCompensation`
- `vcpkg integrate install`
- `vcpkg install boost:x64-windows`
- go to https://www.qt.io/download
- download
- set location to `~\projects\Qt`
- leave chosen `Developer and designer tools` and under `Qt 5.13.0` select `MSVC 2017 64bit`
- cd `~\OpenVR-MotionCompensation\client_overlay` and create `client_overlay.vcxproj.user` with content (with adjusted user and version path):

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project ToolsVersion="14.0" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <PropertyGroup>
    <QTDIR>C:\Users\kevin\projects\Qt\5.13.0\msvc2017_64</QTDIR>
  </PropertyGroup>
</Project>
```

- install openvr? from https://github.com/ValveSoftware/openvr/releases
